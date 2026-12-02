# Liverpool Match Intelligence — Architecture Proposal (v0.1, for review)

Status: **DRAFT — awaiting approval before Phase 1 implementation.**
Date: 2026-12-02

This document covers the eight items requested before any implementation code:
architecture, repository structure, database schema, external providers, costs and
limits, key decisions, a phased plan, and risks/open questions.

> Notation used for provider facts:
> - **Verified**: confirmed on the provider's own documentation during research.
> - **Reported**: found in third-party sources or snippets; must be re-checked by us
>   (with your own free key) before we rely on it.
> - **Unknown**: not found; must be tested.

---

## 1. System architecture

### 1.1 The big picture (plain language)

The app has **three running programs** plus a database, all started by one
`docker compose up` command:

```
                ┌───────────────────────────────────────────────────────────┐
                │                 Your Linux machine (Docker)               │
                │                                                           │
  Browser ──────┼──► [ api ]  FastAPI web server (port 127.0.0.1:8000)      │
 (localhost)    │      │  • serves the React dashboard (built files)        │
                │      │  • JSON API for the dashboard                      │
                │      │  • live updates to the browser (Server-Sent Events)│
                │      ▼                                                    │
                │   [ db ]  PostgreSQL 16                                   │
                │      ▲   • all data, full-text search, job queue          │
                │      │   • LISTEN/NOTIFY to tell the api "something new"  │
                │      │                                                    │
                │   [ worker ]  Python background process                   │
                │      • scheduler: "fetch RSS every 10 min", "poll live    │
                │        match every 30 s while a match is on"              │
                │      • runs jobs: collect news, tag entities, cluster     │
                │        stories, poll match data, send Telegram alerts     │
                └──────┼──────────────┼──────────────┼──────────────┼───────┘
                       ▼              ▼              ▼              ▼
                  News sources   Match-data     AI provider     Telegram
                  (RSS, APIs,    provider       (optional:      Bot API
                   X optional)   (one adapter)  Anthropic /
                                                OpenAI-compatible
                                                / Ollama local)
```

* **api** and **worker** are built from the *same* Python code and Docker image,
  just started with different commands. One codebase, two roles.
* **No Redis, no Celery, no message broker.** PostgreSQL does the job queue
  (a `jobs` table) and the "wake up, there's news" signal (`LISTEN/NOTIFY`).
  We add infrastructure only when measurements show we need it.

### 1.2 The plug-in ("adapter") pattern

Every outside service sits behind a small Python interface (a "Protocol").
The rest of the app only talks to the interface, never to a vendor directly.

| Interface | What it does | First implementations |
|---|---|---|
| `NewsSource` | Fetch new items since last check | `RssSource`, `GuardianApiSource`, later `XApiSource` |
| `MatchDataProvider` | Fixtures, live match state, events, lineups, squads | chosen after the Phase 4 provider test (likely `ApiFootballProvider`), plus `FootballDataOrgProvider` |
| `LLMProvider` | Generate text from a prompt + evidence | `AnthropicProvider`, `OpenAICompatibleProvider` (also covers Ollama, LM Studio, llama.cpp, vLLM), `NullProvider` (AI off) |
| `Notifier` | Deliver a message | `TelegramNotifier` (later: email, ntfy, Discord) |
| `Embedder` (later) | Turn text into vectors for semantic search | Ollama / OpenAI-compatible / none |

Switching vendor = write one new adapter class + change one config value.
Provider-specific IDs are kept in a mapping table (`provider_mappings`), so our
own database IDs never depend on a vendor.

### 1.3 How data flows

**News:** scheduler → `collect_source` job → adapter returns raw items →
normalise (clean URL, strip tracking params, parse dates) → **deduplicate** →
store `article` → `enrich_article` job (tag players/clubs/fixtures, classify
category, reliability and importance) → **cluster into a story** → if
important, queue a notification → the dashboard updates live.

**Live match:** scheduler sees a match today → polls more often as kick-off
approaches → during the match, `poll_live_match` every N seconds → store the
raw provider snapshot → **reconcile** with what we already know (new events,
changed events, cancelled events such as a goal ruled out by VAR, score
corrections) → write changes → queue notifications with a unique
**dedup key** → push to the browser.

**Ask Liverpool:** question → search our own database (full text; vectors later)
→ pick the best evidence → if AI is configured, ask the model to answer *only from
that evidence* and cite it by ID → we check every citation exists → show the answer
with links. With no AI configured, show the ranked evidence list instead.

### 1.4 Live match reconciliation (the hardest part, explained)

Providers make mistakes and send updates late or out of order. Rules:

1. **Store everything raw first** (`provider_snapshots`) with the provider's
   timestamp *and* our ingestion timestamp. This lets us debug and replay.
2. **The provider's latest full snapshot is the truth for the score.** We never
   add up goals ourselves to produce a score, and we never invent anything.
3. **Each event gets a stable identity.** Use the provider's event ID if it has
   one; otherwise a fingerprint (match, type, team, player, minute, extra minute).
   A unique database constraint makes duplicate inserts impossible.
4. **Events can be retracted.** If an event disappears from the provider's feed
   (for example a goal ruled out by VAR), mark it `retracted` instead of deleting
   it, and send a "goal disallowed" alert only if a goal alert was already sent.
5. **Monotonic match status.** `scheduled → live_1h → ht → live_2h → (et) → (pens)
   → ft`. A stale update that would move status backwards is logged and ignored,
   unless the provider explicitly corrects it (postponed/abandoned).
6. **Outages:** exponential backoff, a visible "data delayed since 15:42" banner,
   and a catch-up poll on reconnect. Notifications that would be late by more than
   a configurable threshold are sent marked as "(delayed)" or skipped, according
   to user preference.
7. **Notification idempotency:** every alert has a `dedup_key` such as
   `match:123:event:goal:abc`. The outbox table has a UNIQUE constraint on it, so
   the same goal can never be announced twice, even after a crash and restart.

### 1.5 News: deduplication, story grouping, labelling

* **Exact duplicates:** canonical URL hash (UNIQUE) + content hash.
* **Near duplicates** (same agency copy on several sites): SimHash of title+summary,
  plus PostgreSQL trigram similarity on titles.
* **Story grouping:** articles within a time window (e.g. 48 h) that share key
  entities (same player + same topic such as "injury") and have similar titles
  join the same `story`. Later, vector similarity can improve this.
* **Entity tagging (no AI needed):** a dictionary ("gazetteer") of squad players,
  staff, clubs and aliases ("Salah", "Mo Salah", "Mohamed Salah"), loaded from the
  match-data provider's squad endpoint plus a manually editable alias list.
  AI can optionally improve this later.
* **Reliability label** (shown on every item):
  * `confirmed` — from an official source (club site, competition, manager
    press conference quoted by an official channel).
  * `attributed` — a named outlet or journalist reports it ("according to…").
  * `rumour` — speculative wording ("linked", "monitoring", "could").
  * `opinion` — columns, analysis, fan content.
  Initially rule-based: source tier + wording patterns. Every label stores *how* it
  was decided (`rule:official_source`, `ai:v1`) so you can audit it.
* **Category:** match preview, team news, match report, tactical analysis,
  injury/availability, press conference, transfer, club news, other.
* **Importance score (0–100):** source tier, category, entity prominence, number
  of independent outlets in the story, freshness.

### 1.6 Security model

* The dashboard port is bound to **127.0.0.1 only** in `docker-compose.yml`. Nothing
  on your network or the internet can reach it by default.
* Optional single admin password (hashed) from Phase 1; required automatically if
  you change the bind address. For remote access, we document Tailscale or an
  authenticated reverse proxy instead of opening a port.
* **Secrets** live only in a `.env` file (git-ignored) and are loaded with
  `pydantic-settings` as `SecretStr` (never printed). The frontend only ever sees
  "configured / not configured". A log filter redacts anything that looks like a
  key or token, as a safety net.
* Configuration is validated at startup; the app refuses to start with a clear
  error message rather than running half-configured.
* No secrets in Git: `.gitignore`, `.env.example` with placeholders, and a
  `gitleaks` pre-commit check / CI step.

---

## 2. Repository structure

```
footballnewsaggregator/
├── README.md                    # quick start: clone → .env → docker compose up
├── LICENSE                      # (open question: AGPL-3.0 vs MIT — see §8)
├── .env.example                 # every setting, with placeholders, no secrets
├── .gitignore
├── docker-compose.yml           # db, api, worker (ports bound to 127.0.0.1)
├── Makefile                     # make up / test / migrate / backup / restore
├── config/
│   ├── club.example.yaml        # club, competitions, aliases, timezone
│   └── sources.example.yaml     # RSS feeds and APIs to collect from
├── docs/
│   ├── ARCHITECTURE.md          # this file
│   ├── PROVIDERS.md             # provider evaluation results (filled in Phase 4)
│   ├── OPERATIONS.md            # backups, restore, upgrades, troubleshooting
│   └── adr/                     # short "Architecture Decision Records"
├── backend/
│   ├── pyproject.toml           # dependencies managed with uv
│   ├── Dockerfile               # builds frontend + backend into one image
│   ├── alembic.ini
│   ├── migrations/              # database migrations (Alembic)
│   ├── app/
│   │   ├── main.py              # FastAPI app factory
│   │   ├── settings.py          # validated config (pydantic-settings)
│   │   ├── logging.py           # structlog JSON logging + secret redaction
│   │   ├── db/                  # SQLAlchemy engine, session, base models
│   │   ├── models/              # ORM tables (one file per area)
│   │   ├── api/                 # HTTP routes: news, matches, squad, ask, alerts, settings, health
│   │   ├── services/            # business logic (no HTTP, no vendor code)
│   │   │   ├── news/            # normalise, dedupe, cluster, classify
│   │   │   ├── entities/        # gazetteer + tagging
│   │   │   ├── matches/         # reconciliation, status machine
│   │   │   ├── squad/           # availability tracking
│   │   │   ├── search/          # full-text (later vector) search
│   │   │   ├── ask/             # retrieval + answer + citation checking
│   │   │   └── notifications/   # rules, outbox, retries
│   │   ├── providers/           # ALL vendor-specific code lives only here
│   │   │   ├── news/            # rss.py, guardian.py, x_api.py
│   │   │   ├── matchdata/       # base.py, api_football.py, football_data_org.py
│   │   │   ├── llm/             # base.py, anthropic.py, openai_compatible.py, null.py
│   │   │   └── notify/          # base.py, telegram.py
│   │   └── worker/
│   │       ├── main.py          # worker entry point
│   │       ├── scheduler.py     # recurring schedules (APScheduler)
│   │       ├── queue.py         # Postgres job queue (SKIP LOCKED)
│   │       └── jobs/            # one module per job type
│   └── tests/
│       ├── unit/
│       ├── integration/         # run against a real Postgres in Docker
│       └── fixtures/            # recorded provider responses (no live calls in tests)
├── frontend/
│   ├── package.json
│   ├── vite.config.ts
│   ├── src/
│   │   ├── api/                 # typed client for the backend
│   │   ├── pages/               # ClubNews, MatchCentre, SquadWatch, Ask, Alerts, Settings
│   │   ├── components/
│   │   └── hooks/               # useLiveUpdates (SSE), queries
│   └── tests/
├── scripts/
│   ├── backup.sh                # pg_dump to ./backups
│   └── restore.sh
├── CLAUDE.md                    # instructions for Claude Code working in this repo
└── .github/workflows/ci.yml     # lint, type-check, tests, secret scan
```

---

## 3. Database schema (PostgreSQL)

Conventions: `id` is a `bigint` identity; every table has `created_at` and `updated_at`
(UTC, `timestamptz`). Times are stored in UTC and shown in your configured timezone.

### 3.1 Club configuration and reference data

| Table | Key columns | Notes |
|---|---|---|
| `clubs` | name, short_name, country, is_primary | `is_primary` = the club this install follows |
| `competitions` | name, code (PL, UCL, FAC, EFL), type (league/cup), country | |
| `seasons` | competition_id, label ("2026/27"), start_date, end_date | |
| `tracked_competitions` | club_id, competition_id, enabled | which competitions you follow |
| `teams` | name, short_name, crest_url, club_id (nullable) | opponents are teams too |
| `persons` | full_name, known_as, birth_date, nationality, role (player/manager/staff) | |
| `squad_memberships` | person_id, team_id, season_id, shirt_number, position, from_date, to_date | |
| `aliases` | entity_type, entity_id, alias, normalized_alias | "Mo Salah", "Salah" → person; GIN trigram index |
| `provider_mappings` | entity_type, entity_id, provider, external_id | UNIQUE (provider, entity_type, external_id) — vendor independence |
| `app_settings` | key, value (jsonb) | non-secret runtime settings edited from the UI |

### 3.2 News

| Table | Key columns | Notes |
|---|---|---|
| `sources` | name, kind (rss/guardian/x/official), url_or_handle, tier (official/tier1/tier2/aggregator/fan), default_reliability, enabled, poll_interval_s, etag, last_modified, last_success_at, consecutive_failures, terms_note | `etag`/`last_modified` let us ask "anything new?" cheaply |
| `source_fetch_runs` | source_id, started_at, finished_at, status, items_seen, items_new, http_status, error | health + debugging |
| `authors` | name, normalized_name, outlet | for "search by journalist" |
| `articles` | source_id, author_id, url, canonical_url, url_hash (UNIQUE), external_id, title, summary, excerpt, body_text (only where licence allows), language, published_at, fetched_at, content_hash, simhash, category, reliability, reliability_method, importance, story_id, is_duplicate_of, search_vector (tsvector, GIN) | stores references and short excerpts, not full copyrighted text by default |
| `article_entities` | article_id, entity_type, entity_id, mentions, confidence, method | links articles to players/teams/matches |
| `stories` | headline, category, first_seen_at, last_updated_at, article_count, distinct_sources, top_reliability, importance | a "story" groups many articles |

### 3.3 Matches

| Table | Key columns | Notes |
|---|---|---|
| `matches` | competition_id, season_id, round, home_team_id, away_team_id, kickoff_at, venue, status, minute, home_score, away_score, ht_home, ht_away, et_home, et_away, pen_home, pen_away, provider_of_record, provider_updated_at, last_polled_at, data_delayed_since | the current reconciled state |
| `match_events` | match_id, event_key (UNIQUE per match), provider_event_id, type (goal/own_goal/penalty_goal/penalty_missed/yellow/second_yellow/red/sub/var/injury/period), minute, extra_minute, team_id, person_id, secondary_person_id (assist / player on), detail, var_outcome, status (active/retracted/corrected), provider_ts, first_ingested_at, last_seen_at, revision | never deleted, only retracted |
| `match_lineups` | match_id, team_id, person_id, is_starter, position, shirt_number, formation, provider_confirmed_at | |
| `match_stats` | match_id, team_id, stat_key, value, provider | possession, shots, xG — only if the provider supplies them |
| `provider_snapshots` | provider, resource, resource_key, payload (jsonb), payload_hash, provider_ts, fetched_at | raw audit trail; old rows pruned after N days, except completed-match final snapshots |

### 3.4 Squad Watch

| Table | Key columns | Notes |
|---|---|---|
| `availability_reports` | person_id, status (available/doubtful/injured/suspended/ill/personal/returned_training/returned_match), injury_type, expected_return_text, expected_return_date, evidence_level (official/attributed/rumour), article_id or match_id, quote, reported_at | every claim keeps its source |
| `player_availability` (view) | person_id, current_status, best_evidence_level, last_report_at | derived: latest *official* report outranks newer media rumours, but both are shown |
| `quotes` | person_id (speaker), subject_person_id, match_id, article_id, text, context (pre_match/post_match/other), said_at | manager comments |

### 3.5 Ask Liverpool

| Table | Key columns | Notes |
|---|---|---|
| `ask_conversations` | title, created_at | |
| `ask_messages` | conversation_id, role, content, llm_provider, model, tokens_in, tokens_out, latency_ms | token counts let you see your own AI cost |
| `ask_citations` | message_id, article_id / match_id / event_id, quote_span | every claim → evidence |
| `article_embeddings` (later) | article_id, model, embedding (pgvector) | Phase 8, optional |

### 3.6 Notifications

| Table | Key columns | Notes |
|---|---|---|
| `notification_channels` | kind (telegram), name, config (jsonb, **no secrets** — the bot token stays in `.env`), enabled | e.g. Telegram chat ID |
| `notification_rules` | channel_id, event_type (goal/red_card/penalty/var_major/injury_major/lineup/kickoff/ht/ft/breaking_news), enabled, min_importance, quiet_hours, send_if_delayed | user preferences |
| `notification_outbox` | dedup_key (UNIQUE), channel_id, event_type, payload, status (pending/sending/sent/failed/skipped), attempts, next_attempt_at, last_error, created_at, sent_at | guarantees "exactly one alert" |
| `notification_deliveries` | outbox_id, attempt, http_status, response_excerpt, at | delivery history |

### 3.7 Background jobs

| Table | Key columns | Notes |
|---|---|---|
| `jobs` | kind, payload (jsonb), unique_key (nullable UNIQUE while pending), run_at, status, attempts, max_attempts, locked_by, locked_at, last_error | workers claim jobs with `SELECT … FOR UPDATE SKIP LOCKED` — a standard Postgres pattern that safely shares work |
| `job_runs` | job_id, started_at, finished_at, outcome, duration_ms | |

---

## 4. External data providers and integration options

### 4.1 Match-data providers (live scores, events, lineups)

| Provider | What we found | Fit |
|---|---|---|
| **API-Football (api-sports.io)** | Official site: free plan with **100 requests/day**, all endpoints, no card (*Verified on pricing page summary*). Says all plans include all competitions and endpoints (*Reported*). Free plan limited to **recent seasons** (*Reported* in their own beginner guide). Paid plans add volume (Pro ~7,500/day). Prices conflict across sources (*Reported*, roughly $19–$39/month). Events, lineups and statistics endpoints exist. FA Cup / EFL Cup **event depth: Unknown**. Update latency: **Unknown**. | **Best candidate to test first.** Free tier is enough for fixtures and results but **too small to poll a live match every 30 s** (a 100-minute match at 60 s = ~100 calls, the whole daily quota). Real live use probably needs the lowest paid plan. |
| **football-data.org** | Free tier ~12 competitions incl. Premier League and Champions League, **delayed scores**, ~10 calls/min (*Reported*). Live scores and more competitions on paid tiers (*Reported*, ~€12–€49+/month). FA Cup / EFL Cup on free tier: **Unknown, probably not**. Event detail (cards, subs) on free tier: **Unknown, probably limited**. | Good free **fallback** for fixtures/results/tables for PL and UCL. Not suitable alone for a live match centre on the free tier. |
| **Sportmonks** | Plans priced by number of leagues + call volume; e.g. Advanced €69/month, All-In €129/month (*Reported* from their plans page). Free plan exists with a few small leagues (*Reported*). FA Cup / EFL Cup: **Unknown**. | Strong data, but a monthly cost from day one. Keep as an upgrade option. |
| Enterprise feeds (Sportradar, Opta/Stats Perform) | Commercial contracts, not priced publicly. | Out of scope for a self-hosted hobby install. |
| Official Premier League / UEFA websites | No public, documented API for third parties. | **Not used.** Calling undocumented internal endpoints would be unauthorised scraping. |

**Recommendation:** do not choose yet. In Phase 4, you create free accounts for
API-Football and football-data.org yourself (I will not create accounts), and a
small **provider evaluation script** measures, for one real Liverpool match in each
competition:

* Are fixtures, lineups, goals, assists, cards, subs, penalties and VAR present?
* How many seconds after the real event does it appear (compared with the
  provider's own timestamps and a manual log)?
* How many calls did a full match day use?
* Are historical seasons available on the free tier?

The results go into `docs/PROVIDERS.md`, and we choose with evidence.

### 4.2 News sources

| Source | Access | Notes |
|---|---|---|
| **RSS feeds** (e.g. BBC Sport Liverpool team feed, Liverpool Echo, other outlets that publish RSS) | Free | The backbone. We store headline, summary, link, author and time, and link to the original. Each feed's terms are noted in `sources.terms_note`. Exact feed URLs are verified in Phase 2. |
| **The Guardian Open Platform** | Free developer key, **non-commercial** licence, rate-limited (limits conflict across sources: ~500/day at 1/s vs 5,000/day at 12/s — *Reported*) | Good for searchable, tagged football coverage including match reports. Each user registers their own key. |
| **Official club site (liverpoolfc.com)** | **Unknown** whether an RSS feed or API exists | Used only if an official feed exists or the terms allow it. Otherwise we rely on official club posts reaching us through other permitted channels (e.g. the club's X account via the API). |
| **X (Twitter) API** | Official docs: **pay-per-use, no subscription**; buy credits up front; **post read ≈ $0.005 each** (*Verified on docs.x.com pricing summary*). The $200/month Basic plan is closed to new sign-ups (*Reported*). | **Optional, off by default.** Example: following 15 accounts that post ~20 times a day ≈ 9,000 reads/month ≈ **$45/month**. The app shows a running cost estimate and a hard monthly read cap that you set. |
| Reddit, Google News, unofficial APIs, page scraping | — | **Not used** (terms/scraping concerns). Can be reconsidered per source with explicit terms review. |

### 4.3 AI providers (optional, bring your own key)

| Option | Cost | Notes |
|---|---|---|
| None (default) | Free | Search, filters, rule-based tagging and alerts all work. Ask Liverpool shows ranked evidence instead of a written answer. |
| Anthropic API | Pay per token on your own key | Good at following "answer only from these sources" instructions. |
| Any OpenAI-compatible API | Pay per token | One adapter covers many vendors. |
| **Local models via Ollama / LM Studio / llama.cpp** | Free (your hardware) | Same OpenAI-compatible adapter. Quality depends on model size; at least 16 GB RAM is advisable for useful answers. |

### 4.4 Notifications

| Option | Cost | Notes |
|---|---|---|
| **Telegram Bot API** | Free | Create a bot with @BotFather (you do this), put the token in `.env`, and the app finds your chat ID with a one-time `/start` handshake. Telegram limits bots to roughly 1 message/second per chat, so we queue and pace messages. |

---

## 5. Expected costs and access limitations

| Component | Free path | Likely paid path | Confidence |
|---|---|---|---|
| Hosting | Your Linux machine | — | Certain |
| Match data — fixtures/results only | API-Football free (100/day) or football-data.org free | — | Reported, to be measured |
| Match data — **live match centre for all 4 competitions** | Probably **not achievable on free tiers** (quota or delay limits) | API-Football lowest paid plan (~$19+/month, *Reported*) or Sportmonks (~€69+/month, *Reported*) | Reported, to be measured |
| News (RSS + Guardian) | Free | — | High |
| X/Twitter | — | Pay-per-use, ~$0.005 per post read; tens of dollars/month for modest use | Verified price, usage estimate is ours |
| AI | Local model (free) or off | Your own API key; a typical Ask answer with ~10 evidence snippets is a few thousand tokens | Depends on vendor/model |
| Telegram | Free | — | High |

**Bottom line:** a fully free install can do news, search, squad watch, fixtures,
results and Telegram alerts. A **genuinely live** match centre across all four
competitions very likely needs a small paid data plan. The app will work without
one, showing "scores may be delayed" when on a delayed source.

---

## 6. Key decisions and trade-offs (beginner-friendly)

1. **PostgreSQL does more jobs than "just storage".** It is also our job queue,
   full-text search engine and live-update signal. *Why:* one less service to
   install, back up and debug. *Trade-off:* at very high volume a dedicated queue or
   search engine is faster, but a single-club app is nowhere near that.
2. **Polling, not websockets, for match data.** Most providers only offer "ask me
   again" REST APIs. We poll adaptively: every few hours normally, every 15 min on
   match day, every 15–60 s during a match (set by your quota).
3. **Server-Sent Events (SSE) to the browser.** Simpler than websockets, works through
   proxies, and enough for one-way "here's a new goal" updates.
4. **Same image for api and worker.** *Why:* one build and one set of dependencies.
   A crash in a slow news job can't freeze the web dashboard, because they are
   separate processes.
5. **SQLAlchemy 2.0 (synchronous) + Alembic.** Synchronous code is easier to read and
   debug; FastAPI runs it in a thread pool, which is plenty for one user.
   Alembic gives versioned, reversible database changes.
6. **Rules first, AI second.** Tagging, classification and dedup work without AI
   and are testable. AI improves them later and every AI-made label is marked as such.
7. **Store references, not full articles.** We keep title, summary/excerpt, author,
   time and link. *Why:* copyright and publisher terms. *Trade-off:* "tactical
   analysis" answers are only as good as the excerpts and licensed full text
   (e.g. Guardian API body text under its licence). Optional: store full text only
   for sources whose terms allow it, controlled by a per-source flag.
8. **Evidence-locked AI answers.** The model receives numbered evidence and must cite
   numbers; the server rejects answers with missing or unknown citations and marks
   unsupported sentences. Rumours are labelled as rumours in the evidence the model
   sees, and the prompt forbids stating them as fact.
9. **Club-agnostic from day one.** Nothing says "Liverpool" in code; it comes from
   `config/club.yaml` (club, competitions, timezone, aliases, sources).
   The UI label "Ask Liverpool" becomes "Ask {club short name}".
10. **Python tooling:** `uv` (fast, reliable installs), `ruff` (lint/format),
    `mypy` (types), `pytest`. **Frontend:** Vite, React, TypeScript, TanStack Query,
    React Router, Tailwind CSS, Vitest. All common, well documented, Claude-Code friendly.
11. **Logging:** `structlog` JSON logs with a request/job ID on every line and a
    redaction filter for secrets.

---

## 7. Phased development plan

Each phase ends with working software, tests passing in CI, and a short review
from you before the next starts.

| Phase | Goal | Delivers | You can… |
|---|---|---|---|
| **1. Foundations** | Skeleton that runs | Docker Compose (db/api/worker on 127.0.0.1), FastAPI `/health` + `/ready`, config validation, structlog with redaction, Alembic baseline, Postgres job queue + scheduler skeleton, React shell with the 6 sections (placeholder pages), CI (lint, types, tests, gitleaks), `.env.example`, README quick start, backup/restore scripts, `CLAUDE.md` | `git clone` → `cp .env.example .env` → `docker compose up` → open http://localhost:8000 |
| **2. News collection** | Real news in the dashboard | `sources.yaml`, RSS + Guardian adapters with ETag caching, rate limiting and backoff, URL/content dedup, Club News page with filters, source health in Settings, full-text search API + UI | Read deduplicated Liverpool news and search it |
| **3. Understanding news** | Tagging and labelling | Gazetteer + aliases editor, entity tagging, category/reliability/importance rules, story clustering, Squad Watch v1 (availability from reports, official vs media clearly split) | See stories, labels, and who's injured with sources |
| **4. Match data (non-live)** | Choose a provider with evidence | `MatchDataProvider` interface, two adapters, provider evaluation script + `PROVIDERS.md`, fixtures/results/lineups/squads, Match Centre (fixtures, results, past events) | See fixtures/results for all tracked competitions that the chosen provider covers |
| **5. Live Match Centre** | Live and correct | Adaptive polling, snapshots, reconciliation, retractions, outage banner, SSE live updates, replay tests built from recorded match data | Follow a live match in the dashboard |
| **6. Telegram alerts** | Reliable alerts | Telegram adapter, rules UI, outbox with dedup and retries, delivery history, quiet hours | Get goal/card/line-up/FT alerts exactly once |
| **7. Ask Liverpool** | Evidence-based Q&A | Retrieval over articles/matches/events/quotes, no-AI evidence mode, LLM adapters (Anthropic, OpenAI-compatible/Ollama), citation validation, "insufficient evidence" responses, token-usage display | Ask questions and get cited answers |
| **8. Extensions** | Optional extras | X adapter with monthly read cap and cost meter, pgvector semantic search, AI-assisted tagging, extra notifiers, second-club test config | Turn on paid/AI features when you choose |

---

## 8. Risks and open questions

### Risks

| Risk | Impact | Mitigation |
|---|---|---|
| No free provider gives live events for all four competitions | Live centre incomplete or delayed | Measure in Phase 4; show "delayed/unavailable" honestly; adapter lets you switch or pay later |
| FA Cup / EFL Cup coverage is thinner (late lineups, missing assists/VAR) | Gaps in cup matches | Per-competition coverage flags; UI shows "not supplied by provider" instead of guessing |
| "Tactical" and "high-pressing opponents" questions need advanced stats (PPDA, pressing data) that cheap APIs usually lack | Ask can't answer some questions well | Answer from match reports and available stats, and say plainly when data is insufficient |
| Publisher terms and copyright | Legal exposure for users | Excerpts + links only by default; per-source terms note; no scraping |
| Provider quota exhaustion during a match | Missed live updates | Quota budget per day, live polling has priority, alert when 80% used |
| X costs grow unexpectedly | Surprise bill on the user's own account | Off by default, hard read cap, cost meter |
| Rule-based reliability labels misclassify | Rumours shown as confirmed | Conservative default (unknown → `attributed`, never `confirmed` unless from an official-tier source); labels show their reason; manual override |
| Trademarks (club name/crest) in a public repo | Takedown risk | Generic project name, no crest files in the repo; club name comes from user config |

### Open questions for you

1. **Budget:** are you willing to pay for a match-data plan (roughly $20–$70/month,
   to be confirmed) if free tiers can't do real-time, or should "live" mean
   "best effort on free tiers"?
2. **X/Twitter:** include it in the plan at all, given pay-per-use pricing (roughly
   $0.005 per post read)? If yes, which accounts matter most?
3. **Project name:** keep "Liverpool Match Intelligence", or use a generic name
   (e.g. "Matchday Intel") with Liverpool as the default config? A generic name
   suits the multi-club goal and avoids trademark issues.
4. **Licence:** MIT (simple, permissive) or AGPL-3.0 (anyone who runs a modified
   public service must share their changes)?
5. **Users:** only you, or several people (family/friends) receiving Telegram
   alerts with different preferences? (Affects whether preferences are per channel or per user.)
6. **Remote access:** localhost only, or do you want to reach it from your phone?
   (If yes, Tailscale is the recommended route.)
7. **History depth:** how far back should the archive go? Free tiers may only give
   recent seasons; news history starts from the day collection begins unless a
   source API (like the Guardian) allows backfill.
8. **Timezone and language:** Europe/London and English only to start?
9. **Hardware:** roughly how much RAM does your Linux machine have? (Matters for local AI models.)
10. **Repository access:** this cloud session currently has read-only access to the
    GitHub repo. To commit and push, the repo must be connected with write access.
    Do you want work pushed to GitHub as we go?

---

## Sources consulted (Dec 2026)

* API-Football pricing and guide: https://www.api-football.com/pricing ,
  https://www.api-football.com/news/post/how-to-get-started-with-api-football-the-complete-beginners-guide
* football-data.org terms/pricing: https://api.football-data.org/register ,
  third-party summary https://www.thestatsapi.com/blog/football-data-org-free-tier-limits-2026
* Sportmonks plans: https://www.sportmonks.com/football-api/plans-pricing
* X API pricing: https://docs.x.com/x-api/getting-started/pricing ,
  https://opentermsarchive.org/en/memos/x-replaces-its-dollar200-entry-level-api-plan-with-a-pay-per-use-model/
* Guardian Open Platform: https://groups.google.com/g/guardian-api-talk ,
  https://freeapihub.com/apis/guardian-api

All prices and limits must be re-checked on the official pages before any decision.
