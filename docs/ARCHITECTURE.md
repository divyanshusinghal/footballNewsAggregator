# Liverpool Match Intelligence — Architecture Proposal v0.2

| | |
|---|---|
| **Status** | DRAFT v0.2 — for human review. **No implementation has started.** |
| **Supersedes** | v0.1 (2026-12-02, kept in Git history on this branch) |
| **Date** | 2026-12-02 |
| **Scope** | Self-hosted, single-installation, single-club application (Liverpool FC men's first team by default; club comes from configuration) |

How to read this document:

* **Part A** (§1–§2) says what changed since v0.1 and why: one record per review item.
* **Part B** (§3–§13) is the revised design itself.
* **Part C** (§14–§17) covers the database model, the phased plan, risks and decisions.

Provider facts are marked **Verified** (checked on the provider's own documentation),
**Reported** (third-party or unconfirmed; must be re-checked) or **Unknown** (must be tested).

---

# Part A — Architecture review

## 1. Review summary

v0.1 had the right overall shape: one Python codebase, PostgreSQL, a worker, and adapters
for every vendor. The review found it too optimistic in six places:

1. **Live reconciliation** assumed every provider response was complete and in order.
2. **Notifications** claimed "can never be sent twice", which no external messaging API
   can guarantee.
3. **Adapters** had no shared data contract, so each vendor's quirks would leak into the
   core logic.
4. **Articles and stories** risked merging away individual source records.
5. **Provenance** was tracked at article level, not at the level of individual claims
   ("Salah is out for 3 weeks").
6. **Operations and security** (quota, monitoring, retention, authentication) were
   described, but not designed.

v0.2 fixes these without adding new infrastructure. The runtime is still **PostgreSQL +
one API process + one worker process**, plus a one-shot migration step.

## 2. Change record

Each record lists: **What changed · Why · Problem solved · Cost/complexity.**
Complexity is rated Low, Medium or High relative to v0.1.

### C1. Live match reconciliation engine (→ §8)
* **What changed:**
  * Each adapter now declares which fields each response covers ("coverage masks").
  * Events go through a matching cascade: provider ID, then fingerprint, then tolerant
    match.
  * Event history is append-only (revisions).
  * An event is retracted only after the provider repeatedly confirms it is gone.
  * Stale updates are detected with per-resource version checks.
  * The status state machine now covers exceptional states (suspended, abandoned,
    postponed, awarded, extra time, penalties, two-legged aggregates).
  * A match is "finalised" after a settle period.
  * Deterministic replay tests are required.
* **Why:** real feeds send partial payloads, re-order or drop events, change scorers
  later, and briefly show goals that VAR then removes.
* **Problem solved:** v0.1 would have treated a missing field in a partial response as a
  deletion, so we would retract real goals or announce phantom ones.
* **Cost/complexity:** Medium. Concentrated in one module that is heavily tested. No
  extra infrastructure or money.

### C2. Honest notification delivery guarantees (→ §9)
* **What changed:**
  * Uses a transactional outbox: the domain change and the "notification intent" are
    written in the same database transaction.
  * The guarantee is now stated precisely: **an intent is recorded at most once per
    event; delivery is at-least-once with best-effort duplicate suppression**.
  * Telegram has no idempotency key, so a crash between "sent" and "recorded" can cause
    a duplicate.
  * Ambiguous sends get an explicit `unknown` state, with a per-event-type policy
    (retry or give up).
  * Each alert has an expiry time.
  * Corrections are sent as follow-ups or message edits.
* **Why:** v0.1 claimed "never twice". That is not achievable against an external API.
* **Problem solved:** the design no longer promises something it can't deliver, and the
  rare failure is handled on purpose instead of by accident.
* **Cost/complexity:** Low. One extra table and a recovery rule.

### C3. Canonical internal data contract (→ §5)
* **What changed:**
  * Versioned Pydantic models are the only shape that adapters may emit: NewsItem,
    Fixture, MatchState, MatchEvent, Lineup, StatLine, SquadMember, AvailabilityClaim.
  * A "not supplied" marker is kept separate from `null`.
  * There is one registry of canonical statistic names.
  * Contract tests check every adapter.
* **Why:** without a contract, every vendor's naming, IDs and gaps leak into the core
  logic and the UI.
* **Problem solved:**
  * Provider independence becomes real rather than aspirational.
  * "Never invent data" becomes enforceable, because the core can tell "0 assists" apart
    from "assists not supplied".
* **Cost/complexity:** Medium upfront (models and mapping code). Lowers the cost of every
  later adapter.

### C4. Source-preserving article/story model (→ §6)
* **What changed:** there are now three layers:
  * `source_items`: an immutable record of exactly what was received.
  * `articles` (one per publication) with `article_versions` for headline and summary
    edits.
  * `stories`: one underlying development, linked to articles many-to-many with a role
    (original, follow-up, syndicated copy, contradiction, opinion).
  * Syndicated copies are grouped, never deleted.
  * Story merges and splits are audited.
* **Why:** v0.1's `is_duplicate_of` and single `story_id` could lose individual reports,
  and miscount ten copies of one agency story as ten confirmations.
* **Problem solved:**
  * Every original report survives.
  * Grouping can be corrected.
  * The "how many *independent* sources?" count is accurate.
* **Cost/complexity:** Low–Medium. More tables, same infrastructure.

### C5. Claim-level provenance and evidence (→ §7)
* **What changed:**
  * New `claims` table for atomic statements (e.g. "Player X: injured, hamstring,
    expected back mid-January").
  * New `evidence` table linking each claim to an exact article version and text span,
    or to a raw provider payload.
  * Each claim records its evidence level, attribution chain (who first reported it)
    and extraction method/version.
  * Squad Watch, AI answers and notifications must reference claims or evidence.
* **Why:** the brief requires that every important claim can be traced to its original
  source, and that confirmed fact, attributed report and rumour stay distinguishable.
* **Problem solved:** auditable answers, a "why does it say this?" view on every item,
  and no silent upgrading of a rumour into a fact.
* **Cost/complexity:** Medium. Extraction is rule-based first. AI extraction is optional
  and labelled.

### C6. Polling and quota management (→ §10)
* **What changed:**
  * A per-provider policy covers limits per minute, per day and per month, the reset
    time, and a reserve.
  * Usage counters are persisted.
  * Requests are prioritised (live match beats line-ups, which beat fixtures sync, which
    beats backfill).
  * Live polling intervals are computed from the remaining budget.
  * Conditional HTTP requests (ETag) are used for feeds.
  * Each source has a circuit breaker.
  * There is a quota dashboard.
* **Why:** free and low tiers are small (e.g. 100 requests/day, *Reported*), and one live
  match can consume a day's quota.
* **Problem solved:** the app won't run out of quota mid-match or break provider terms.
  It degrades gracefully instead.
* **Cost/complexity:** Low–Medium. Runs in the worker plus one table. No Redis: only the
  worker calls providers, so limiting can happen inside that one process.

### C7. Gated, practical provider evaluation (→ §11)
* **What changed:**
  * A formal evaluation is now a gate before any match-data provider is chosen.
  * It has must-pass criteria: all four competitions, live events, latency, historical
    depth, licence, cost.
  * Each criterion has a weighted score.
  * A recording harness tests real matches.
  * Latency is measured with a documented method.
  * Licence review follows a checklist.
  * The evaluation harness moves **earlier** in the plan, because the matches needed
    (FA Cup third round, EFL Cup ties) happen on fixed dates.
* **Why:** v0.1 said "measure later". Without real matches, a choice can't be justified.
* **Problem solved:** we avoid committing to a provider that turns out to lack cup
  competitions or live events.
* **Cost/complexity:**
  * Low in code (a recorder CLI).
  * Medium in calendar time: evaluation spans several real match weeks.
  * A short paid trial may be needed to test live latency. That is your decision; I
    will not purchase anything.

### C8. Operations: monitoring, recovery, backup, retention (→ §12)
* **What changed:**
  * Liveness, readiness and detailed status endpoints.
  * A worker heartbeat.
  * System alerts to an admin Telegram chat.
  * Docker health checks and restart policies.
  * Log rotation.
  * Automatic backup before every migration, plus scheduled rotated backups.
  * A monthly restore test.
  * A data-retention table with a daily prune job.
  * Rebuild commands for derived data.
* **Why:** a self-hosted app has no operations team. Failures must be visible and
  recoverable by a beginner.
* **Problem solved:**
  * Silent failure (worker dead during a match, full disk, failing backups).
  * Data growth from raw payloads.
  * Unclear recovery steps.
* **Cost/complexity:** Low. Scripts, scheduled jobs and documentation. Prometheus is
  optional, not required.

### C9. Security model revision (→ §13)
* **What changed:**
  * **Authentication is always on**, including on localhost. Localhost alone is not a
    security boundary: DNS rebinding and cross-site requests can reach it from a browser.
  * The first-run admin setup uses a one-time token.
  * Login uses argon2 password hashes, secure session cookies, CSRF/Origin checks, a
    Host allowlist and login rate limiting.
  * Users get a `users` table with `admin` / `viewer` roles.
  * A remote-access policy: Tailscale preferred, a reverse proxy with TLS acceptable,
    port-forwarding refused.
  * The app refuses to start on a non-local bind address without HTTPS or explicit
    opt-in.
  * PostgreSQL has no host port.
  * Secrets support `*_FILE` (Docker secrets) and are redacted from URLs.
  * Feed HTML is sanitised and a Content Security Policy is set.
  * Server-side request forgery (SSRF) guards apply to user-added source URLs.
  * The LLM is protected against prompt injection.
  * Containers run as a non-root user.
* **Why:** v0.1 made authentication optional and didn't consider browser-based attacks
  on localhost, malicious feed content, or several people using one installation.
* **Problem solved:**
  * Accidental exposure.
  * Cross-site attacks.
  * XSS from feeds.
  * Key leakage through logged URLs.
  * Unclear behaviour with more than one user.
* **Cost/complexity:** Low–Medium. Uses standard libraries. Adds a login screen.

### C10. Infrastructure proportionality (→ §3.3)
* **What changed:**
  * An explicit list of rejected infrastructure, each with the measurable trigger that
    would justify reconsidering it.
  * One addition: a one-shot `migrate` container. It runs database migrations, after an
    automatic backup, before the API and worker start.
* **Why:** to keep the system operable by one person on one Linux box.
* **Problem solved:** prevents creeping complexity, and prevents the API and worker
  racing to migrate the database.
* **Cost/complexity:** None. The migrate container is the same image.

### C11. Retained and clarified: optional AI, provider independence, multi-club (→ §3.4)
* **What changed:**
  * Optional AI tasks sit behind an `Enricher` interface. Every AI output is labelled
    with model and prompt version and is provenance-tracked.
  * "Primary club" becomes `followed_teams`, so v1 follows one team, but a second team
    is just configuration.
  * Competition rules (two legs, extra time, penalties) come from configuration, not
    code.
* **Why:** to keep the original non-negotiables while fixing the items above.
* **Problem solved:** prevents AI or Liverpool-specific assumptions creeping into the
  core.
* **Cost/complexity:** Low.

### C12. Revised phase plan (→ §15)
* **What changed:**
  * The provider evaluation harness becomes Phase 2, running in the background while
    other phases proceed.
  * Authentication, backups and contracts move into Phase 1.
  * Every phase has exit criteria.
* **Why:** the competition calendar, not our coding speed, limits when the provider
  decision can be made. Security and operations are cheaper to build in early than to
  retrofit.
* **Cost/complexity:** none extra. Same work, different order.

---

# Part B — Revised design

## 3. Architecture overview

### 3.1 Principles

1. **Never invent data.** Unknown stays unknown and is shown as such.
2. **Preserve originals.** Raw inputs are kept, within retention and licence limits.
   Everything else can be rebuilt from them.
3. **Every important claim is traceable** to a source, a time and an extraction method.
4. **Vendors live only in adapters.** The core speaks the canonical contract.
5. **AI is an optional enhancer,** never a dependency.
6. **Proportionate infrastructure.** PostgreSQL does storage, queue, search and signalling.
7. **Safe by default.** Authentication on, localhost bind, secrets out of Git and logs.

### 3.2 Revised architecture diagram

```
 ┌──────────────────────────── Docker Compose (one Linux host) ─────────────────────────────┐
 │                                                                                          │
 │  ┌──────────┐  1. runs first, then exits                                                 │
 │  │ migrate  │  pre-migration backup ─► alembic upgrade head                              │
 │  └────┬─────┘                                                                            │
 │       ▼                                                                                  │
 │  ┌─────────────────────────────── PostgreSQL 16 (no host port) ───────────────────────┐  │
 │  │ reference data │ raw_payloads │ source_items/articles/stories │ claims/evidence    │  │
 │  │ matches/events/revisions │ notification intents+outbox │ jobs │ quota │ users      │  │
 │  │ full-text search (tsvector + pg_trgm) │ LISTEN/NOTIFY │ (later: pgvector)          │  │
 │  └───────▲─────────────────────────────────────────────────────────────▲──────────────┘  │
 │          │ read/write                                       read/write │                 │
 │  ┌───────┴───────────────────────┐            ┌────────────────────────┴──────────────┐  │
 │  │ api  (FastAPI, uvicorn)       │            │ worker (same image)                   │  │
 │  │ • auth, sessions, CSRF        │◄─NOTIFY────│ • scheduler (adaptive intervals)      │  │
 │  │ • JSON API + React static     │            │ • job runner (SKIP LOCKED)            │  │
 │  │ • SSE live stream             │            │ • quota manager + circuit breakers    │  │
 │  │ • health / status / metrics   │            │ • ingestion → normalise → contract    │  │
 │  │ • NEVER calls providers;      │──enqueue──►│ • reconciliation engine               │  │
 │  │   enqueues jobs instead       │            │ • enrichment (rules; optional AI)     │  │
 │  └───────▲───────────────────────┘            │ • outbox dispatcher (notifications)   │  │
 │          │ 127.0.0.1:8000 only                │ • backups, pruning, heartbeat         │  │
 └──────────┼────────────────────────────────────┴───────┬───────────────────────────────┘──┘
            │                                            │ outbound HTTPS only
     Browser (local, or via                ┌─────────────┼──────────────┬─────────────────┐
     Tailscale / TLS reverse proxy)        ▼             ▼              ▼                 ▼
                                      ┌─────────┐  ┌───────────┐  ┌───────────┐  ┌──────────────┐
                                      │ News    │  │ Match-data│  │ LLM       │  │ Notifier     │
                                      │ adapters│  │ adapter   │  │ adapter   │  │ adapter      │
                                      │ RSS,    │  │ (chosen   │  │ (optional:│  │ (Telegram)   │
                                      │ Guardian│  │ after     │  │ Anthropic,│  │              │
                                      │ X (opt) │  │ evaluation│  │ OpenAI-   │  │              │
                                      └────┬────┘  └─────┬─────┘  │ compat.,  │  └──────┬───────┘
                                           │             │        │ Ollama)   │         │
                                           ▼             ▼        └─────┬─────┘         ▼
                                    ══════════ canonical contract (§5) ═════════   outbox (§9)
```

Key rule: **only the worker talks to external providers.** The API enqueues a job when a
user clicks "refresh now". This one rule makes quota control, rate limiting and retries
simple, because they all live in one process.

### 3.3 Infrastructure: what we deliberately do not add

| Not added | Instead | Reconsider only when (measurable trigger) |
|---|---|---|
| Redis / RabbitMQ / Celery | `jobs` table with `SKIP LOCKED`; `LISTEN/NOTIFY` | Job queue latency p95 > 5 s at normal load, or > 50 jobs/s sustained |
| Elasticsearch / OpenSearch | PostgreSQL full-text + `pg_trgm` | Search p95 > 1 s on the real archive, or relevance needs Postgres can't meet |
| Separate vector database | `pgvector` extension (later phase) | > ~5 million vectors, or recall/latency measured as insufficient |
| Kubernetes / microservices | 1 image, 2 long-running roles, 1 one-shot migrate | Never, for the single-installation scope |
| Prometheus + Grafana | Built-in status page; optional `/metrics` endpoint for users who already run Prometheus | User choice; not required |
| Separate frontend web server | FastAPI serves the built React files | Static asset load is measurably slow (unlikely) |
| Second match-data provider in production | One provider of record per match | Evaluation shows the chosen provider has gaps that a free second source fills |

### 3.4 Configuration, multi-club and optional AI

* **`config/club.yaml`** (validated at startup) holds:
  * followed team(s) and display names
  * tracked competitions with their rule profile (league, two-legged knockout, single
    match with extra time and penalties)
  * timezone and language
  * alias seeds
  * notification defaults
* **No club names in code.** The UI section is labelled "Ask {short_name}".
* **v1 follows one team per installation.** The schema already supports several
  (`followed_teams`), so a second club is a configuration change plus data backfill.
* **AI tasks** sit behind two interfaces:
  * `LLMProvider`: Anthropic, any OpenAI-compatible API (including Ollama, LM Studio,
    llama.cpp, vLLM), or Null.
  * `Enricher`: entity disambiguation, claim extraction, summarisation, Ask answers.
* **Every AI output stores** provider, model, prompt template version, input evidence
  IDs and token counts.
* **When AI is off,** each enricher falls back to its rule-based version or is skipped,
  and the UI says so.

## 4. Component responsibilities (updated)

| Component | Owns | Must not |
|---|---|---|
| **migrate** (one-shot) | Pre-migration `pg_dump`; `alembic upgrade head`; exit non-zero on failure so api/worker don't start | Run at any time other than startup or upgrade |
| **api** | Authentication and sessions; HTTP API; serving the UI; SSE stream; health, status, metrics; enqueueing user-triggered jobs; reading derived views | Call external providers; hold secrets for providers; run long jobs |
| **worker: scheduler** | Computing the next run time of every recurring task from match calendar, quota and priority; enqueueing jobs | Execute provider calls directly |
| **worker: job runner** | Claiming jobs, running them with timeouts, retries with backoff, dead-lettering after `max_attempts` | Hold a database transaction open during an HTTP call |
| **worker: quota manager** | Per-provider token buckets, persisted usage counters, priority admission, parsing provider rate-limit headers, circuit breakers | Allow a lower-priority request to consume the live-match reserve |
| **adapters** (news, match, LLM, notifier) | Vendor HTTP, auth headers, pagination, mapping into the canonical contract, declaring coverage masks and request costs | Contain business rules; write to the database directly |
| **ingestion service** | Writing `raw_payloads` and `source_items`; normalising; dedup; creating articles, versions and events through the contract | Delete raw records outside the retention job |
| **reconciliation engine** | Applying match snapshots: version checks, event matching, revisions, retraction confirmation, status machine, finalisation, conflict flags | Infer events or scores not supplied by the provider |
| **enrichment** | Entity tagging, classification, claim extraction, story assignment (rules first; AI optional) | Overwrite source text; upgrade evidence levels without an official source |
| **squad service** | Deriving player availability from claims with documented precedence | Show a media claim as official |
| **ask service** | Retrieval, evidence packing, LLM call, citation validation, "insufficient evidence" responses | Answer without citations; pass instructions found in articles to tools |
| **notification service** | Rules → intents (same transaction as the domain change); outbox dispatch; pacing; corrections; expiry | Claim exactly-once delivery |
| **ops jobs** | Heartbeat, backups, restore test, pruning, system alerts | Prune data still referenced as evidence by retained claims (see §12.4) |

## 5. Canonical internal data contract

**Location:** `backend/app/contracts/`. These are Pydantic models, exported as JSON Schema
into `docs/contracts/` for reference.

**Versioning:**
* `CONTRACT_VERSION` follows semantic versioning.
* Adapters declare which version they emit.
* A breaking change needs a migration note and updates to the adapters.

### 5.1 Shared conventions
* **Times** are UTC `datetime` with timezone. The match clock is `minute` + `added_minute`
  (e.g. 45+2) + `period`.
* **IDs:** canonical objects carry `refs: list[ExternalRef(provider, kind, id)]`. Our
  internal IDs are assigned on ingestion via `provider_mappings`.
* **Tri-state fields:** every optional fact is one of:
  * a value
  * `Null` — the provider explicitly says there is none
  * `NotSupplied` — the provider didn't cover it

  The core never turns `NotSupplied` into a value. This is how "never invent" is
  enforced in code.
* **Coverage:** each payload carries `coverage: set[Field]` listing what the response was
  authoritative for. For example, a fixtures-list response covers status and score but
  *not* events.
* **Source stamps** on every object:
  * `provider`
  * `provider_ts` (if supplied)
  * `fetched_at`
  * `raw_payload_id`
  * `adapter_version`

### 5.2 Contract objects

| Object | Key fields |
|---|---|
| `NewsItem` | source_key, external_id/url, canonical_url, title, summary, excerpt, body (only if licence flag allows), authors[], published_at, updated_at, language, categories_hint[], media_refs[] |
| `Fixture` | competition_code, season, stage/round, leg (1/2/None), home/away TeamRef, kickoff_at, kickoff_confirmed (bool), venue, status |
| `MatchState` | fixture ref, status, period, minute, score{home,away}, halftime/fulltime/extra-time/penalty scores, aggregate (if supplied), winner (if supplied), coverage |
| `MatchEvent` | provider_event_id (optional), type (enum), period, minute, added_minute, team, player, secondary_player (assist / player on / player off), detail (e.g. `penalty`, `own_goal`, `second_yellow`), var: {decision, outcome}, provider_ts |
| `Lineup` | team, formation, starters[{player, position, shirt, grid?}], bench[], coach, status (`predicted` / `confirmed`), provider_confirmed_at |
| `StatLine` | scope (team / player), subject, period (full / 1H / 2H), stat_key (from the canonical registry), value, unit, provider_definition_note |
| `SquadMember` | player, team, shirt, position, from/to dates |
| `AvailabilityClaim` | player, status, injury_type, expected_return (text + optional date range), evidence_level, attributed_to, evidence (span) |

**Event types (enum):**
* goal, own_goal, penalty_goal, penalty_missed, penalty_saved
* yellow, second_yellow, red, card_rescinded
* substitution
* var_review, var_decision
* injury, period_start, period_end
* other (kept with raw detail)

**Canonical stat registry:**
* A table plus code constant: `possession_pct`, `shots_total`, `shots_on_target`,
  `xg`, `passes_completed`, `ppda`, …
* Each key has a definition, and an adapter must map provider keys explicitly.
* Unmapped stats stay in the raw payload and are **not** shown as canonical.

**Contract tests:**
* For every adapter, recorded responses are mapped and validated against the schema.
* Golden-file comparison catches unintended mapping changes.
* *Licensing note:* real provider responses are **not committed** to the public repo
  unless the licence permits. Tests use synthetic fixtures with the same shape; real
  recordings stay in a local, git-ignored folder (see §11.5).

## 6. News model: source records, articles and stories

```
 raw_payloads ──1:n──► source_items ──n:1──► articles ──1:n──► article_versions
  (bytes as received)   (one per item per      (one per         (title/summary edits
                         source, immutable)     publication)      over time)
                                                  │
                                    n:m (role, confidence, method)
                                                  ▼
                                               stories ──(merge/split audit)──► story_events
                                          (one underlying development)
```

* **`source_items`**:
  * One row per item as it appeared in a specific source fetch, keyed by
    (source, external_id or canonical URL).
  * Never edited.
  * The same article seen in two feeds gives two `source_items` and one `article`.
* **`articles`**:
  * One per publication (canonical URL + outlet).
  * If the publisher later edits the headline or summary, a new `article_versions` row
    is added. Evidence spans point to a specific version, so a quote stays verifiable
    after the original page is edited.
* **Syndication:**
  * Near-identical text from different outlets (agency copy) gets the same
    `syndication_group_id`.
  * Both articles are kept.
  * The group counts as **one** independent source when we count independent sources.
* **`stories`**:
  * A story is one underlying development, such as "Player X hamstring injury reported,
    2026-12-01".
  * `story_articles` links articles with a role:
    * `original` (first or primary report)
    * `follow_up`
    * `syndicated`
    * `contradicts`
    * `opinion`
    * `official_confirmation`
  * Each link also stores a confidence and its method (`rule:v1`, `ai:model@prompt_v3`,
    `manual`).
  * An article may belong to several stories. A match report touches several
    developments.
* **Story continuity:**
  * An optional `parent_story_id` links follow-on developments into a thread (injury
    reported → scan result → back in training).
  * A full "topic" layer is deferred until it is needed.
* **Merges and splits** are recorded in `story_events`, so wrong groupings are reversible
  and auditable. Manual corrections always win over automated ones.
* **Independence count:**
  * `stories.independent_source_count` counts distinct *originating* outlets.
  * It excludes syndicated copies.
  * It excludes reports attributed to another outlet ("according to The Athletic…"
    counts for The Athletic, not for the outlet repeating it).

## 7. Provenance and evidence

### 7.1 Claims
A **claim** is one atomic statement about the world that the app may show or rely on:

| Claim type | Example |
|---|---|
| `availability` | Player X — injured (hamstring), expected return mid-January |
| `lineup_prediction` / `lineup_confirmed` | Player Y to start |
| `quote` | Manager said "…" about Player X, pre-match |
| `transfer_interest` | Club Z monitoring Player W |
| `match_fact` | Goal, 67', Player X — from provider |
| `tactical_observation` | "Struggled against high press in first half" — attributed to a match report |

Each claim stores:
* **subject** entity, predicate/type, value (JSON)
* **valid time** (when it is said to be true) and **recorded time** (when we learned it)
* **evidence_level:**
  * `official` (club, competition or the provider of record for match facts)
  * `attributed` (named outlet or journalist)
  * `rumour` (speculative wording)
  * `opinion` (columns, analysis)
* **asserted_by** — the outlet and author publishing it
* **attributed_to** — the outlet or person they cite, if any
* **extraction method and version** (`rule:availability_v2`, `ai:…`, `manual`)
* **supersedes / superseded_by** — newer claims replace older ones without deleting them

### 7.2 Evidence
An **evidence** row links a claim to proof:

* **article evidence:** `article_version_id` + character span + a short quote, at most
  ~300 characters, so the exact words survive even if excerpts are pruned
* **match evidence:** `raw_payload_id` + JSON pointer (e.g. `/response/0/events/12`), or a
  `match_event_revision_id`
* **manual evidence:** an admin note with a URL

### 7.3 Rules
1. **No claim without evidence.** A database constraint plus a service check enforce it.
2. **Evidence level is never upgraded** by aggregation. Ten rumours remain rumours. Only
   an `official` source creates an `official` claim.
3. **Derived views state their reasoning.** Squad Watch availability is *derived* from
   claims:
   * the latest `official` claim wins
   * newer media claims are shown beside it, labelled
   * the UI shows "based on: [claim → evidence → link]"
4. **AI answers** (Ask): every sentence that states a fact must cite evidence IDs from
   the retrieval set. The server validates the citations; uncited factual sentences are
   removed or flagged. The retrieval set, prompt template version and model are stored
   for audit.
5. **Notifications** carry the claim or event ID they announce. Delivery history links
   back to the evidence.

**Complexity note:** rule-based claim extraction starts with the high-value types
(availability, quote, lineup_confirmed). Other types are added later, or only with AI
enabled.

## 8. Live match reconciliation

### 8.1 Inputs and versioning
* Every response is stored in `raw_payloads` first:
  * provider, resource, resource key
  * payload hash
  * `provider_ts` (if supplied) and `fetched_at`
* Identical payload hashes are recorded as "seen again" without reprocessing.
* **Per-resource version check:**
  * Each (match, resource type) keeps a `last_applied_provider_ts` and a
    `last_applied_fetched_at`.
  * A snapshot whose `provider_ts` is older than the last applied one is **stale**. It is
    stored and logged, but not applied.
  * If the provider supplies no timestamps, ordering falls back to fetch order. Because a
    single worker fetches sequentially, fetch order is reliable.

### 8.2 Partial snapshots (coverage masks)
* Every adapter operation declares what it covers. For example:
  * a fixtures-by-date list covers `status, score`
  * fixture detail covers `status, score, events, lineups, stats`
* Reconciliation **only changes fields in the coverage mask**. A field absent from a
  partial response is not changed and never treated as deleted.
* Retraction logic (§8.4) only runs on responses whose coverage includes the
  **complete** event list.

### 8.3 Event identity and matching cascade
For each incoming event:
1. **Provider event ID** match, if the provider supplies stable IDs.
2. **Fingerprint match:** (type family, team, player, period, minute ± 0).
3. **Tolerant match:** same type family and team, minute within ±2, and player equal or
   either side unknown. This catches corrected minutes and late-filled scorers.
4. **No match:** a new event.

Matched events whose content differs get a new **revision**. Examples:
* scorer changed (including goal ↔ own goal)
* assist added
* minute corrected
* yellow upgraded to second yellow or red
* penalty detail added

`match_events` holds the current state. `match_event_revisions` is append-only, with the
raw payload each revision came from.

Ambiguous matches (two candidates) are **not guessed**. A new event is created and a
`reconciliation_issues` row flags it for the status page.

### 8.4 Event lifecycle and retractions

```
provisional ─► active ─► corrected (new revision, still active)
     │           │
     └───────────┴──► retracted (VAR disallowed / provider removal)  ─► (reinstated, rare)
```

* **provisional:** the provider marks it as under VAR review, or the user enabled a
  "VAR-safe delay" (default 0 s; options 30/60/120 s) before goals are considered
  notifiable.
* **Retraction by absence** needs:
  * a full-coverage snapshot without the event
  * confirmed by **N consecutive full snapshots** (default 2) spanning at least 30 s

  This prevents flicker caused by provider glitches.
* **Explicit retraction:** a VAR event saying "goal disallowed", or a `card_rescinded`
  event. This applies immediately.
* **Reinstatement:** if a retracted event reappears consistently, it is reinstated as a
  new revision. Retracted rows are never deleted.

### 8.5 Score rules
* **The score comes from the provider's `MatchState`.** It is never computed by counting
  our events.
* **Score decreases** are applied when the snapshot is full-coverage and either:
  * a matching retraction exists, or
  * the decrease is confirmed by N consecutive snapshots.

  Otherwise they are held and flagged.
* **Event/score disagreement** (e.g. score 2–1 but only 2 goal events) is shown as
  "event details incomplete". We do not invent the missing goal.

### 8.6 Match status state machine

```
 scheduled ─► (kickoff_delayed) ─► live_1h ─► ht ─► live_2h ─► ft
                                                        │
                                                        ├─► awaiting_et ─► et_1h ─► et_ht ─► et_2h ─► aet
                                                        │                                       │
                                                        │                                       └─► awaiting_pens ─► pens ─► ft_pens
                                                        └─► (two-legged tie: aggregate resolved by tie rules)

 exceptional (from any non-final state):
   postponed ─► (rescheduled: new kickoff_at, back to scheduled)
   suspended / interrupted ─► resumes to the previous live state, or ─► abandoned
   abandoned ─► (replayed as a new match, or result awarded) ─► awarded
   cancelled
```

* **Transitions are validated** against an allowed-transition table generated from the
  competition's rule profile (e.g. no extra time in a Premier League match).
* **Backward moves** (e.g. `ft` → `live_2h`, when a provider declared full time early)
  are accepted only when confirmed by N consecutive snapshots. They are recorded in
  `match_status_history` and announced as a correction, only if a full-time alert was
  already sent.
* **Kick-off times** carry `kickoff_confirmed`, because Premier League TV picks change
  dates and times. Notifications use the latest confirmed time.
* **Two-legged ties:**
  * A `ties` table holds both legs and the aggregate as supplied.
  * If the provider supplies no aggregate, we display the sum of the two official leg
    scores, labelled "calculated".
  * That is the only arithmetic permitted, and only on official final scores.

### 8.7 Finalisation and post-match corrections
* A match is `finalised` after `ft`/`aet`/`ft_pens` plus a settle period (default 2 h).
* **Later provider changes** (e.g. goal credited to another player the next day) are
  applied as revisions with the reason `post_match_correction`.
* These produce no real-time alert. They appear in a "corrections" digest if the user
  enables it.

### 8.8 Outages and catch-up
* **On provider failure:** backoff with jitter, then a circuit breaker. The UI shows
  "Live data delayed since HH:MM (provider error)".
* **On recovery:**
  * fetch one full-coverage snapshot and reconcile normally
  * events that happened during the outage are applied in minute order
  * their notifications follow the expiry policy (§9.4)

### 8.9 Verification (required before Phase 6 exits)
* **Replay tests:** recorded or synthetic snapshot sequences, including VAR goal
  reversals, scorer changes, premature FT, suspended matches, extra time and penalties,
  and two-legged ties, must produce the expected final state.
* **Property tests:**
  * applying the same sequence with duplicated snapshots converges to the same final
    state
  * delayed partial snapshots also converge to the same final state
* **Idempotency test:** reprocessing all `raw_payloads` for a match from scratch yields
  the identical final state (the "rebuild" command).

## 9. Notifications: transactional outbox, honest guarantees

### 9.1 Flow

```
 domain change (e.g. new goal revision)  ┐
 + notification_intent (dedup_key)       ├─ ONE database transaction
 + outbox rows (one per matching channel)┘
                    │
        dispatcher (worker) claims due rows with SKIP LOCKED
                    │
   mark 'sending' (commit) ─► call Telegram ─► record result (commit)
```

* **`notification_intents`:** one row per notifiable happening, with a unique
  `dedup_key`, e.g. `goal:match_812:event_55:rev_1` or
  `lineup_confirmed:match_812:team_1`.
  * A duplicate insert is a no-op.
  * Reprocessing the same snapshot can never create a second intent.
* **`notification_outbox`:** one row per (intent, channel), with a unique constraint.

### 9.2 What we guarantee — stated precisely
| Guarantee | Strength |
|---|---|
| A notifiable happening is recorded as an intent | **At most once** (unique constraint) and **atomically with the change** (same transaction). An event is never stored without its notification being queued, or vice versa. |
| An intent is delivered to Telegram | **At least once attempted, within its expiry.** Normally exactly one message arrives. |
| No duplicates | **Not guaranteed.** Telegram's `sendMessage` has no idempotency key. If the worker crashes after Telegram accepted the message but before we recorded success, the row is left in `sending`. |

### 9.3 Ambiguous outcomes (`sending` too long, or a timeout after the request was sent)
* The state becomes `unknown`.
* A per-event-type policy decides what happens next:
  * **`retry`** (at-least-once; a duplicate is possible): default for goal, red card,
    penalty and full-time alerts. A duplicate is less harmful than a missing goal.
  * **`give_up`** (at-most-once; a miss is possible): default for kick-off, half-time
    and low-importance news.
* Policies can be changed in Settings. Every `unknown` row is visible in the delivery
  history.

### 9.4 Retry, pacing, expiry
* **Telegram `429` responses:** honour `retry_after` from the response.
* **Server errors (`5xx`) and network errors:** exponential backoff with jitter, up to
  `max_attempts`.
* **`400`/`403`** (chat not found, bot blocked): permanent failure. The channel is
  marked unhealthy and a system alert is raised.
* **Pacing:** at most about 1 message/second per chat and a global cap. Limits follow
  Telegram's Bot FAQ guidance (*Reported*; verify in Phase 7).
* **Expiry (TTL) per type:** goals 15 min, line-ups until kick-off, FT 60 min, news
  6 h. Expired rows become `expired`, and can optionally be rolled into a digest. A
  "goal" alert never arrives 40 minutes late without being labelled.
* **Ordering:** for each (match, channel), messages are sent in intent order.

### 9.5 Corrections
* For a retracted or corrected event whose alert was **sent**, a correction intent is
  created, e.g. "Goal disallowed after VAR review (67')".
* If the original Telegram `message_id` is stored, the original message can also be
  edited (`editMessageText`). The edit is in addition to the correction, not instead of
  it, so users who already read the original see the change.
* If the original was never sent, no correction is sent.

## 10. Polling and API quota management

### 10.1 Provider policy (configuration + database)
Each provider has:
* `limits`: per second, minute, day, month; reset time and timezone
* `cost per operation` (e.g. "fixture detail incl. events = 1 request")
* `reserve` (e.g. keep 40% of the daily quota for live matches)
* `min_interval_live`, `max_interval_live`

Defaults ship *conservatively below* documented limits. The user can lower them, not
raise them past the documented maximum, without an explicit override.

### 10.2 Enforcement
* **In the worker:**
  * a token bucket per provider (requests per second or minute)
  * persisted counters in `provider_usage` per day and month, which survive restarts
  * a reconcile step from provider rate-limit headers, if the adapter parses them
    (e.g. remaining-requests headers; *Reported* for API-Football)
* **Priority admission:**

| Priority | Examples |
|---|---|
| P0 | Live match state for the followed team |
| P1 | Line-ups from T-90 min, kick-off status |
| P2 | Fixtures, results, standings sync; post-match corrections |
| P3 | Squad and player refresh, historical backfill, provider evaluation recording |

  A request is admitted only if `remaining − reserve_for_higher_priorities ≥ cost`.
  Otherwise it is deferred to after the quota resets.

### 10.3 Adaptive match-data schedule (defaults)

| Situation | Interval |
|---|---|
| No followed match within 48 h | Fixtures/results every 12 h |
| Match within 48 h | Every 3 h (kick-off time changes) |
| Match day, before T-90 min | Every 30 min |
| T-90 min → kick-off | Every 5 min (line-ups typically appear about 60 min before kick-off) |
| Live (1H, 2H, extra time) | `clamp(remaining_live_budget / expected_remaining_polls, min_interval_live, max_interval_live)` |
| Half-time / awaiting extra time | Every 2 min |
| After FT | +5 min, +15 min, +60 min, +24 h (corrections) |

**Worked example**, API-Football free tier (100 requests/day, *Reported*):
* Background budget ≈ 10 requests; P1 line-ups ≈ 18 requests (90 min / 5 min).
* That leaves ≈ 70 for a ~115-minute live window including half-time.
* So the interval is ≈ 100 s. That is **not** "live" in any meaningful sense.
* The status page states this plainly ("Free tier: updates every ~100 s").

### 10.4 News sources
* **Conditional GET** (`ETag` / `If-Modified-Since`). A `304 Not Modified` costs almost
  nothing.
* **Polling interval:**
  * per source: default 15 min; minimum 5 min for official sources on match day
  * per host: minimum 60 s between requests to the same host
* **Honour signals:** `Retry-After`, the feed's `<ttl>`, and `429` responses.
* **Jitter** of ±10% on intervals, so the app doesn't make bursty requests.
* **Generic User-Agent:** `LiverpoolMatchIntelligence/0.x (+repo URL)`, with no personal
  data.
* **X (optional):**
  * `since_id` cursors
  * a monthly read cap with a hard stop
  * a cost meter (reads × documented price)

### 10.5 Circuit breakers
* **Per source/provider:**
  * the circuit opens after 5 consecutive failures, for 5 min, then 15 min, then 60 min
  * a half-open probe checks recovery
* **During a live match,** the match-data breaker uses a shorter cooldown (30 s → 2 min)
  but still respects the quota.
* **State is visible** on the status page and triggers system alerts (§12.2).

## 11. Provider evaluation (selection gate)

### 11.1 Gate
**No match-data provider is selected, and no paid plan is recommended, until this
evaluation is complete and you have reviewed `docs/PROVIDERS.md`.**

### 11.2 Must-pass criteria (any failure rules the provider out, unless you accept the gap explicitly)
1. **Competitions:** Premier League, Champions League, FA Cup and EFL Cup are all present
   for the **current season**, including the rounds Liverpool plays. Checked through the
   API, not marketing pages.
2. **Live events:** goals, cards (yellow, second yellow, red), substitutions and penalties
   are delivered *during* matches, in at least the PL and UCL.
3. **Latency:** median event delay ≤ 60 s and p95 ≤ 180 s on the tier we would use. These
   targets are open for your adjustment.
4. **Licence:** permits personal, self-hosted use; local storage of fetched data for the
   archive; and publishing an open-source adapter. Caching and redistribution terms are
   understood.
5. **Cost:** within your stated budget at the polling rate needed for criterion 3.
6. **Documentation:** a documented, supported API. No reliance on undocumented endpoints.

### 11.3 Scored criteria (weights adjustable)
| Criterion | Weight | How measured |
|---|---|---|
| Event completeness (assists, VAR, own goals, injuries, penalty detail) | 15 | Compare against official match report after FT |
| Correction behaviour (VAR reversals, scorer changes) | 10 | Observed in recorded sequences |
| Line-up timing and accuracy | 10 | Minutes before kick-off; match against official team sheet |
| Latency (beyond must-pass) | 15 | Method in §11.4 |
| FA Cup / EFL Cup depth (vs PL) | 10 | Same checks on cup matches |
| Historical depth on the tier (seasons, events, line-ups) | 10 | Query past seasons for all four competitions |
| Statistics (team/player, xG, pressing metrics) | 5 | Presence and definitions |
| Squad/player data and ID stability | 5 | Same IDs across endpoints and over weeks |
| Rate limits vs our schedule | 10 | Calls per match day from the recorder |
| Reliability during test window | 5 | Errors, timeouts, outages observed |
| Terms clarity and support | 5 | Licence checklist answers |

### 11.4 Method
* **Recorder harness (Phase 2):**
  * a CLI that polls a provider at a fixed rate during selected matches
  * stores raw payloads locally (git-ignored)
  * maps them through the canonical contract
* **Ground truth:**
  * A manual event log made with a small "mark event" command (type + wall-clock time)
    while following the match live. The broadcast delay is recorded and corrected for.
  * Official match reports and team sheets are the reference for completeness.
* **Latency** = provider first-seen time − ground-truth wall-clock time.
* **Matches:**
  * at least two live Liverpool matches per competition where the calendar allows
  * at least one match **with a VAR intervention**
  * at least one cup match with extra time or penalties
* **If Liverpool have no fixture** in a competition during the window (e.g. eliminated
  from the EFL Cup), we use other fixtures of that competition. Historical-data checks
  cover all four competitions regardless.
* **Calendar dependency:** EFL Cup later rounds and the FA Cup third round normally fall
  in December–January. Missing that window delays a full cup evaluation by weeks. This
  is why the recorder is Phase 2.
* **Candidates:**
  * API-Football and football-data.org first: free tiers, accounts created by you.
  * Sportmonks only if both fail must-pass criteria.
  * A paid trial or first month only with your explicit approval.
* **API usage:** the recorder respects the quota manager. On a free tier it may only
  achieve coarse polling. That itself is a finding.

### 11.5 Licence checklist (answered per provider, linked to clauses)
* Personal and non-commercial use allowed?
* Can fetched data be stored indefinitely in a local archive? What about after the
  subscription ends?
* Can raw responses be committed to a public repo as test fixtures? Assume **no**
  unless stated.
* Attribution requirements (logos, text) in the UI?
* Restrictions on displaying live data (e.g. betting-related, delays)?
* Can an open-source project ship an adapter? Can users bring their own key?

### 11.6 Deliverable
`docs/PROVIDERS.md` contains:
* the scorecard
* the must-pass results
* latency charts (median/p95 per competition)
* gaps per competition
* licence answers
* projected monthly cost at the required polling rate
* a recommendation

You decide.

## 12. Operations: monitoring, recovery, backup, retention

### 12.1 Health and status
| Endpoint | Meaning |
|---|---|
| `GET /health/live` | The process is up (Docker healthcheck) |
| `GET /health/ready` | Database reachable, migrations at head, config valid |
| `GET /api/status` (authenticated) | Worker heartbeat age; job queue depth and oldest pending job age; dead-letter count; per-source last success, consecutive failures and circuit state; per-provider quota used/remaining and reset time; live-match data freshness; notification backlog and `unknown`/failed counts; database size and free disk; last backup time and result; last restore test result |
| `GET /metrics` (optional, off by default) | Prometheus text format, for users who already run Prometheus |

### 12.2 System alerts (to an admin Telegram chat, through the same outbox)
* Worker heartbeat older than 2 min, as detected by the API process.
* Match-data provider failing, or data older than 3× the expected interval, **during a
  live match**.
* Quota at ≥ 80% before 18:00 local time, or the live reserve breached.
* Backup failed, or no successful backup for more than 36 h.
* Notification channel permanently failing.
* Disk space under 10% free.

System alerts are rate-limited, at most one per type per 30 minutes.

### 12.3 Recovery
* **Docker:** `restart: unless-stopped`; healthchecks; api and worker depend on
  `migrate` completing successfully and the database being healthy.
* **Jobs:** every job is idempotent. Jobs locked for longer than their timeout are
  reclaimed at worker start and periodically. After `max_attempts`, a job moves to
  `dead`, which is visible and can be retried from the UI.
* **Worker restart mid-match:** the scheduler rebuilds its plan from the database. A
  full snapshot is fetched immediately, then reconciled (§8.8).
* **Rebuild commands** (`make rebuild-…`) recompute derived data from preserved inputs:
  * search vectors
  * stories
  * player availability
  * match state from `raw_payloads`
* **Logs:** structlog JSON to stdout. Docker `json-file` log rotation (e.g. 10 MB × 5)
  prevents a full disk.

### 12.4 Backups and restore
* **Scheduled:**
  * daily `pg_dump -Fc` by the worker into `./backups`
  * rotation: 7 daily, 4 weekly, 6 monthly
* **Before every migration:** the `migrate` container takes a backup automatically.
* **Restore test:**
  * a monthly job restores the latest backup into a temporary database
  * runs row-count and migration-head checks
  * drops the database and records the result
* **Contents:** backups contain no secrets, because secrets live only in `.env`. Back up
  `.env` separately, ideally encrypted. `docs/OPERATIONS.md` shows how.
* **Off-machine copies:** documented with restic or rclone (user choice, optional).
  Optional encryption of backup files with `age`.
* **Restore procedure:**
  1. `make restore FILE=…`
  2. stop the worker
  3. restore
  4. run migrations
  5. start
  6. verify status

  Documented step by step for beginners.

### 12.5 Data retention (defaults, configurable)
| Data | Default retention | Notes |
|---|---|---|
| `raw_payloads` (live polls) | 30 days | Except the final full snapshot per match, kept for the archive *if the licence permits*; otherwise deleted at the licence-required point |
| `raw_payloads` (news fetches) | 14 days | `source_items` keep the parsed item |
| `source_items`, `articles` metadata, `stories`, `claims` | Indefinite | The archive |
| Article excerpt/body | Per source licence flag | Body text only for sources whose terms allow it |
| Evidence quotes (≤ 300 characters) | Kept as long as the claim exists | Short quotation for verification |
| `jobs` (done) / `job_runs` | 14 / 30 days | |
| `fetch_runs` | 30 days | Aggregated daily stats kept for 1 year |
| `notification_outbox` / attempts | 180 days | |
| Ask conversations | Until the user deletes them | Per user |
| Application logs | Docker rotation (~50 MB) | |
| Backups | 7 daily / 4 weekly / 6 monthly | |

The prune job runs daily. It never deletes a raw payload that is still the **only**
evidence for a retained claim, unless the licence requires deletion. In that case the
evidence row keeps its quote and URL and is marked `source_pruned`.

### 12.6 Upgrades
1. `git pull`
2. `docker compose build`
3. `docker compose up -d`. The `migrate` container backs up the database, then migrates.

A failed migration leaves the old containers' data untouched. Rollback means restoring
the pre-migration backup and checking out the previous tag.

## 13. Security model

### 13.1 Threats considered (proportionate to a home-hosted app)
* Accidental exposure to the LAN or internet.
* **Browser-based attacks on localhost:**
  * Cross-site request forgery (CSRF): a site you visit submits requests to your local
    app.
  * DNS rebinding: a malicious domain re-points to `127.0.0.1` so its page can read the
    app.
* Malicious content in feeds:
  * cross-site scripting (XSS) via HTML
  * prompt injection aimed at the LLM
* Server-side request forgery (SSRF): user-added source URLs pointing at internal
  services.
* Secret leakage: logs, error pages, URLs containing `api-key=` query parameters, the
  frontend bundle, backups.
* Supply-chain risk from dependencies.

### 13.2 Authentication and sessions
* **Always on.** There is no unauthenticated mode, even on localhost.
* **First run:**
  * the app prints a one-time setup token to the logs (or reads `ADMIN_SETUP_TOKEN_FILE`)
  * you open the dashboard, enter the token, and create the admin account
  * the token expires after use or after 24 h
* **Passwords:** argon2id hashes. Login rate limiting: 5 attempts per 15 min per IP and
  account, then backoff.
* **Sessions:**
  * server-side `user_sessions` table
  * cookie is `HttpOnly`, `SameSite=Strict`, and `Secure` when served over HTTPS
  * idle timeout 7 days (configurable)
  * a "log out everywhere" control
* **CSRF:** `SameSite=Strict` plus an `Origin`/`Referer` check on every state-changing
  request.
* **DNS rebinding:** a `Host` header allowlist (`localhost`, `127.0.0.1`, plus configured
  hostnames). Other hosts get `400`.
* **Headers:** a strict Content Security Policy (no inline scripts), `X-Frame-Options:
  DENY`, `Referrer-Policy: same-origin`.
* **Telegram bot:** answers only allowlisted chat IDs. Linking a chat uses a one-time
  code shown in the dashboard (`/link 123456`).

### 13.3 Users and roles (multi-user implications)
* **Roles:**
  * `admin`: settings, sources, credentials status, user management
  * `viewer`: read everything; own notification rules and own Ask history
* **Shared across users:** one club configuration, one set of provider keys, one archive.
  This is **not** multi-tenant: users cannot have different clubs or keys.
* **Per user:** notification channels and rules, Ask conversations, UI preferences.
* **Implications made explicit:**
  * Viewers consume the admin's provider quota and AI tokens (through Ask).
  * The admin can set an Ask daily token limit per user.
  * The audit log records who changed settings.
* v1 UI may ship with admin-only. The schema includes `users` and roles now, because
  adding them later is a painful migration.

### 13.4 Remote access policy
| Option | Status |
|---|---|
| Localhost only (default) | ✅ |
| **Tailscale / WireGuard** to reach the host from your phone | ✅ Recommended. No open ports. Documented. |
| Reverse proxy with automatic TLS (e.g. Caddy) + app auth | ⚠️ Allowed, documented, with a warning to keep software updated |
| Router port-forward of plain HTTP | ❌ The app refuses to start if bound to a non-loopback address without either `TRUST_PROXY_TLS=true` (behind a TLS proxy) or an explicit `ALLOW_INSECURE_LAN_HTTP=true` |

### 13.5 Secrets
* **Sources:** environment variables or `*_FILE` variants (Docker secrets). `.env` is
  created with `chmod 600` guidance and is git-ignored.
* **Validation:** `.env.example` holds placeholders only. Startup validation fails clearly
  when a required secret is missing.
* **Not stored in the database in v1.** The UI shows *configured / not configured* and a
  "test connection" button, never values.
* **If UI-editable keys are requested later,** they would be encrypted with a key from
  `APP_ENCRYPTION_KEY_FILE`. Deferred, because it adds key-management burden.
* **Redaction:**
  * a structlog processor masks known secret values and patterns
  * the shared HTTP client strips query strings such as `api-key=` and `Authorization`
    headers from logs and error messages
* **Error responses** to the browser never include stack traces or upstream URLs.
* **In CI:** secret scanning with gitleaks on every push.

### 13.6 Network and container hardening
* PostgreSQL has **no published host port**. Only the API is published, on
  `127.0.0.1:8000`.
* Containers run as a non-root user. No Docker socket is mounted.
* **SSRF guard for user-added source URLs:**
  * HTTPS/HTTP only
  * the resolved IP must not be private, loopback or link-local
  * redirects are re-checked
  * response size and timeout limits apply
  * the admin can allowlist a LAN host explicitly
* **Dependencies:** lockfiles (uv, npm). Dependabot or Renovate alerts. Base images are
  pinned by digest.

### 13.7 Content and AI safety
* **Feed HTML is sanitised** server-side (allowlist sanitiser). The UI renders text, not
  raw HTML. Remote images are optional, because they reveal your IP to publishers.
* **Article text given to an LLM** is wrapped as quoted data. The model has **no tools**
  and no ability to act. Outputs are validated (citations must reference the provided
  evidence IDs). Instructions appearing inside articles have no effect beyond the text
  answer, and the validator strips uncited claims.

---

# Part C — Model, plan, risks

## 14. Revised database model

Conventions:
* `id bigint identity`
* `created_at` / `updated_at timestamptz` (UTC)
* append-only tables have no `updated_at`
* **(new)** = new in v0.2; **(chg)** = changed from v0.1

### 14.1 Identity, configuration, audit
| Table | Key columns |
|---|---|
| `users` **(new)** | email_or_username, password_hash, role (admin/viewer), is_active, last_login_at |
| `user_sessions` **(new)** | user_id, token_hash, expires_at, ip, user_agent |
| `audit_log` **(new)** | user_id, action, target, before, after (jsonb), at |
| `app_settings` | key, value (jsonb), updated_by |
| `followed_teams` **(chg, replaces clubs.is_primary)** | team_id, display_name, short_name, priority |
| `competitions` | code, name, type, rule_profile (jsonb: legs, extra_time, penalties, away_goals=false) |
| `seasons` | competition_id, label, start_date, end_date |
| `competition_stages` **(new)** | season_id, name (league phase, R3, QF…), order, legs |
| `tracked_competitions` | followed_team_id, competition_id, enabled |
| `teams` | name, short_name, country, crest_url |
| `persons` | full_name, known_as, birth_date, nationality, primary_role |
| `team_memberships` **(chg)** | person_id, team_id, season_id, role (player/manager/staff), shirt, position, from_date, to_date |
| `aliases` | entity_type, entity_id, alias, normalized_alias, source (seed/manual/provider) |
| `provider_mappings` | provider, entity_type, external_id, entity_id — UNIQUE (provider, entity_type, external_id) |

### 14.2 Providers, ingestion, quota
| Table | Key columns |
|---|---|
| `providers` **(new)** | key, kind (news/match/llm/notify), enabled, adapter_version, licence_notes, licence_reviewed_at |
| `provider_policies` **(new)** | provider_id, limits (jsonb), reserve_pct, min/max_interval_live, op_costs (jsonb) |
| `provider_usage` **(new)** | provider_id, window (day/month), window_start, used, last_header_remaining |
| `circuit_states` **(new)** | provider_or_source, state, failures, opened_at, next_probe_at |
| `fetch_runs` **(chg, generalised)** | provider_id/source_id, operation, started_at, finished_at, status, http_status, items_seen, items_new, error |
| `raw_payloads` **(chg, replaces provider_snapshots)** | provider_id, source_id, resource, resource_key, payload (jsonb or compressed bytea), payload_hash, provider_ts, fetched_at, coverage (text[]), retention_class, pruned_at |

### 14.3 News
| Table | Key columns |
|---|---|
| `sources` | provider_id, name, kind, url_or_handle, tier (official/tier1/tier2/aggregator/fan), default_evidence_level, allows_body_text, enabled, poll_interval_s, etag, last_modified, terms_note |
| `authors` | name, normalized_name, outlet |
| `source_items` **(new)** | source_id, raw_payload_id, external_id, url, canonical_url, first_seen_at, article_id — UNIQUE (source_id, external_key) |
| `articles` **(chg)** | outlet, canonical_url, url_hash UNIQUE, published_at, current_version_id, syndication_group_id, language, category, category_method, importance |
| `article_versions` **(new)** | article_id, version_no, title, summary, excerpt, body_text (nullable), content_hash, simhash, observed_at, search_vector (GIN) |
| `article_authors` **(new)** | article_id, author_id |
| `syndication_groups` **(new)** | representative_article_id, method, created_at |
| `article_entities` | article_version_id, entity_type, entity_id, mentions, confidence, method |
| `stories` **(chg)** | headline, category, parent_story_id, first_seen_at, last_updated_at, independent_source_count, top_evidence_level, importance, status (active/merged/split) |
| `story_articles` **(new)** | story_id, article_id, role, confidence, method, added_at — UNIQUE (story_id, article_id) |
| `story_events` **(new)** | story_id, action (merge/split/relink), related_story_id, actor (rule/ai/user_id), reason, at |

### 14.4 Provenance
| Table | Key columns |
|---|---|
| `claims` **(new)** | claim_type, subject_type, subject_id, predicate, value (jsonb), valid_from, valid_to, recorded_at, evidence_level, asserted_by_outlet, asserted_by_author_id, attributed_to (text/entity), method, method_version, supersedes_claim_id, story_id, match_id, status (active/superseded/retracted) |
| `evidence` **(new)** | claim_id, kind (article_version/raw_payload/match_event_revision/manual), ref_id, json_pointer, span_start, span_end, quote (≤300 characters), url, captured_at, source_pruned (bool) |

### 14.5 Matches
| Table | Key columns |
|---|---|
| `matches` **(chg)** | competition_id, season_id, stage_id, tie_id, leg, home_team_id, away_team_id, kickoff_at, kickoff_confirmed, venue, status, period, minute, score fields (ft/ht/et/pens), provider_of_record, finalised_at, data_delayed_since |
| `ties` **(new)** | stage_id, team_a_id, team_b_id, aggregate_a, aggregate_b, aggregate_source (provider/calculated), winner_team_id |
| `match_resource_versions` **(new)** | match_id, resource, last_applied_provider_ts, last_applied_fetched_at, last_payload_hash |
| `match_status_history` **(new)** | match_id, from_status, to_status, raw_payload_id, accepted (bool), reason, at |
| `match_events` **(chg)** | match_id, event_key UNIQUE per match, provider_event_id, current_revision_id, lifecycle (provisional/active/retracted), absence_count, first_seen_at |
| `match_event_revisions` **(new, append-only)** | event_id, revision_no, type, period, minute, added_minute, team_id, person_id, secondary_person_id, detail, var (jsonb), change_reason (new/correction/retraction/reinstatement/post_match_correction), raw_payload_id, applied_at |
| `lineups` **(chg)** | match_id, team_id, status (predicted/confirmed), formation, provider_confirmed_at, raw_payload_id, version_no |
| `lineup_entries` | lineup_id, person_id, is_starter, position, shirt, grid |
| `stat_definitions` **(new)** | stat_key, label, unit, definition |
| `match_team_stats` / `match_player_stats` **(chg)** | match_id, team_id / person_id, period, stat_key, value, raw_payload_id |
| `reconciliation_issues` **(new)** | match_id, kind (ambiguous_match/score_event_mismatch/status_regression/held_score_decrease), details, raw_payload_id, resolved_at |

### 14.6 Squad Watch
| Table / view | Key columns |
|---|---|
| `player_availability` **(view, chg)** | person_id, derived_status, best_evidence_level, latest_official_claim_id, latest_media_claim_id, last_changed_at. Derived from `claims` of type `availability` |
| (`availability_reports` from v0.1 is **replaced** by `claims` + `evidence`) | |

### 14.7 Ask
| Table | Key columns |
|---|---|
| `ask_conversations` | user_id, title |
| `ask_messages` | conversation_id, role, content, llm_provider, model, prompt_version, tokens_in, tokens_out, latency_ms, validation_result |
| `ask_retrievals` **(new)** | message_id, item_type, item_id, rank, score |
| `ask_citations` **(chg)** | message_id, sentence_index, evidence_id / claim_id / article_version_id / match_event_revision_id |
| `article_embeddings` (later) | article_version_id, model, embedding (pgvector) |

### 14.8 Notifications
| Table | Key columns |
|---|---|
| `notification_channels` **(chg)** | user_id, kind, name, config (jsonb, no secrets), healthy, linked_at |
| `notification_rules` **(chg)** | user_id, channel_id, event_type, enabled, min_importance, var_safe_delay_s, ambiguous_policy (retry/give_up), ttl_s, quiet_hours |
| `notification_intents` **(new)** | dedup_key UNIQUE, event_type, subject (match/claim/story), subject_id, payload, correction_of_intent_id, created_at |
| `notification_outbox` **(chg)** | intent_id, channel_id, UNIQUE (intent_id, channel_id), status (pending/sending/sent/unknown/failed/expired/skipped), attempts, next_attempt_at, expires_at, external_message_id, last_error |
| `notification_attempts` **(chg)** | outbox_id, attempt_no, started_at, finished_at, outcome, http_status, retry_after_s, error_excerpt |

### 14.9 Jobs and operations
| Table | Key columns |
|---|---|
| `jobs` | kind, priority, payload, unique_key, run_at, status (pending/running/done/failed/dead), attempts, max_attempts, timeout_s, locked_by, locked_at, last_error |
| `job_runs` | job_id, started_at, finished_at, outcome, duration_ms |
| `worker_heartbeats` **(new)** | worker_id, version, last_beat_at, current_job_id |
| `backup_runs` **(new)** | kind (scheduled/pre_migration/restore_test), started_at, finished_at, file, size_bytes, status, error |
| `system_alerts` **(new)** | kind, severity, message, first_at, last_at, count, resolved_at |

**Indexes worth naming now:**
* GIN on `article_versions.search_vector`
* GIN trigram on `aliases.normalized_alias` and `articles` titles
* `(match_id, status)` on `notification_outbox`
* `(status, run_at, priority)` on `jobs`
* `(subject_type, subject_id, claim_type, recorded_at)` on `claims`

## 15. Revised phased implementation plan

Each phase ends with:
* passing CI (lint, type-check, tests, secret scan)
* updated documentation
* a short demo checklist
* **your review before the next phase**

| # | Phase | Delivers | Exit criteria |
|---|---|---|---|
| **1** | **Foundations** | Compose (`migrate`, `api`, `worker`, `db` with no host port); config validation; structlog + redaction; Alembic baseline including users, jobs, heartbeats, backups; job queue + scheduler skeleton; **authentication** (first-run token, sessions, CSRF, Host allowlist); health/status endpoints; backup/restore scripts + pre-migration backup; contracts package skeleton; React shell with the 6 sections + login; CI; `README`, `OPERATIONS.md`, `CLAUDE.md` | Fresh clone → `docker compose up` → set up admin → see the status page. Backup and restore demonstrated. No secrets in logs (test). |
| **2** | **Provider evaluation harness** (runs in the background over the following weeks) | Match-data contract v1; API-Football and football-data.org adapters (read-only); quota manager v1; recorder CLI; ground-truth "mark event" CLI; historical coverage checker for all four competitions; `PROVIDERS.md` template | The recorder captures a full match within the quota. Historical checks produce a table for all four competitions. **The evaluation itself completes when enough real matches have been recorded** (Dec–Feb). |
| **3** | **News ingestion and search** | Source registry; RSS + Guardian adapters; conditional GET; circuit breakers; SSRF guard; `raw_payloads` → `source_items` → `articles`/`versions`; syndication detection; HTML sanitising; Club News page; full-text search with filters (player, club, competition, source/journalist, category, date, keywords) | Deduplicated feed with no lost source records; search p95 < 1 s on test data; source health visible |
| **4** | **Enrichment, provenance, Squad Watch** | Gazetteer + alias editor; entity tagging; category/importance rules; claims + evidence (availability, quote, lineup_confirmed); stories with roles, merges/splits; independence count; Squad Watch with official vs media split and "why" view | Every Squad Watch entry traces to evidence; manual story merge/split works; rule-quality spot-check documented |
| **5** | **Match data (non-live) + reconciliation core** *(after you approve a provider from Phase 2)* | Chosen adapter hardened; fixtures/results/line-ups/stats; ties and aggregates; status machine; event revisions; replay + property test suite; Match Centre (fixtures, results, timelines) | Replay suite green, including VAR reversal, scorer change, premature FT, extra time/penalties, two-legged tie, abandoned match; rebuild-from-raw yields identical state |
| **6** | **Live Match Centre** | Adaptive scheduler with budget-based live interval; P0–P3 admission; outage banner and catch-up; SSE live updates; data freshness indicator | Live match followed end-to-end on the chosen tier; quota never exceeded; simulated provider outage recovers correctly |
| **7** | **Notifications** | Telegram adapter + chat linking; rules UI per user; intents + outbox in the same transaction; dispatcher with pacing, 429 handling, expiry, `unknown` policy, corrections/edits; delivery history; system alerts routed to the admin chat | Crash-injection tests: no lost intents; duplicates only in the documented ambiguous window; expired alerts not sent as fresh |
| **8** | **Ask {club}** | Retrieval over articles/claims/matches/events/quotes; no-AI evidence mode; LLM adapters (Anthropic, OpenAI-compatible/Ollama); citation validator; "insufficient evidence" responses; per-user token limits; audit storage | Evaluation set of ~30 questions: 100% of factual sentences cited; rumours never stated as fact; insufficient-evidence cases answered honestly |
| **9** | **Extensions** (optional, each separately approved) | X adapter with cap + cost meter; pgvector semantic search; AI-assisted extraction/clustering; viewer-account UI; extra notifiers; second-club configuration test | Per item |

**Critical path:** Phase 1 → Phase 2 (start recording before the FA Cup third round) →
Phases 3 and 4 in parallel with recording → provider decision → Phases 5 to 8.

## 16. Outstanding risks

| # | Risk | Likelihood / impact | Mitigation in this design | Residual |
|---|---|---|---|---|
| R1 | No affordable provider passes all must-pass criteria (especially cup live events and latency) | Medium / High | Gate in §11; per-competition coverage flags; honest "delayed/unavailable" UI | You may need to accept a gap or pay |
| R2 | Free-tier live polling is too coarse to feel "live" (~100 s) | High / Medium | Budget-based intervals; stated plainly in the UI | Real-time needs a paid tier |
| R3 | Evaluation window missed (cup rounds pass before the harness is ready) | Medium / Medium | Harness is Phase 2; historical checks don't depend on the calendar | Cup live evaluation may slip to the next round or season |
| R4 | Provider licence forbids long-term storage or public test fixtures | Medium / Medium | Licence checklist; synthetic fixtures; retention classes | Archive depth may be limited |
| R5 | Duplicate Telegram message in the crash window | Low / Low | Documented; per-type policy; visible `unknown` state | Accepted by design |
| R6 | Rule-based claim extraction misses or mislabels | Medium / Medium | Conservative evidence levels; "why" view; manual correction; optional AI | Some manual curation needed |
| R7 | Advanced tactical questions lack data (PPDA, pressing) | High / Low–Medium | Ask answers from available reports and states insufficiency | Feature limited by data |
| R8 | Publisher terms for RSS or body text vary | Medium / Medium | Per-source terms note and `allows_body_text` flag; excerpts and links by default | Requires per-source review |
| R9 | Beginner operator misconfigures remote access | Low / High | Refuse-to-start rules; Tailscale guidance; auth always on | Depends on following the docs |
| R10 | Schema complexity slows early phases | Medium / Low | Tables introduced phase by phase, not all in Phase 1 | Slightly more upfront modelling |
| R11 | Club trademarks in a public repo | Low / Medium | Generic code; club data only in user config; no crest assets committed | Decision on project name pending |

## 17. Decisions needed from you

Carried over from v0.1 (still open):
1. **Budget** for match data, roughly $20–70/month (*Reported* prices), if free tiers fail
   the latency or competition criteria. Do you also approve a possible *one-month paid
   trial* solely for evaluation?
2. **X/Twitter:** include in Phase 9 at all? Monthly spend cap?
3. **Project name:** keep "Liverpool Match Intelligence", or a generic name with Liverpool
   as the default config?
4. **Licence:** MIT or AGPL-3.0?
5. **Remote access:** localhost only, or Tailscale from day one?
6. **History depth** wanted for the archive.
7. **Timezone/language:** Europe/London, English?
8. **Hardware** (RAM/CPU/disk), for local AI and retention sizing.

New in v0.2:

9. **Latency targets** for must-pass (proposed median ≤ 60 s, p95 ≤ 180 s). Acceptable?
10. **VAR-safe delay** default for goal alerts: 0 s (fastest, may announce goals later
    disallowed) or 60 s?
11. **Ambiguous-send policy defaults:** retry for goal/red/penalty/FT (possible
    duplicate), give up for others (possible miss). Agree?
12. **Users:** admin-only UI in v1 (schema ready for viewers), or viewer accounts in v1?
13. **Retention defaults** in §12.5. Agree, or do you want longer raw retention for
    debugging?
14. **Ground-truth logging:** will you (or someone) log events manually during a few
    evaluation matches? Without this, latency can only be estimated against official
    minute stamps, which is less precise.
15. **Approve Phase 1 scope** as listed in §15.

---

## Sources consulted (Dec 2026; re-verify before decisions)
* API-Football pricing and guide: https://www.api-football.com/pricing ,
  https://www.api-football.com/news/post/how-to-get-started-with-api-football-the-complete-beginners-guide
* football-data.org: https://api.football-data.org/register ,
  https://www.thestatsapi.com/blog/football-data-org-free-tier-limits-2026
* Sportmonks: https://www.sportmonks.com/football-api/plans-pricing
* X API pricing: https://docs.x.com/x-api/getting-started/pricing
* Guardian Open Platform: https://groups.google.com/g/guardian-api-talk
* Telegram Bot API (`sendMessage`, `editMessageText`, `retry_after`) and Bot FAQ rate
  guidance: https://core.telegram.org/bots/api , https://core.telegram.org/bots/faq —
  to be re-verified in Phase 7.
