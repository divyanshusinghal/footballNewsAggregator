# Architecture Amendments v0.2.1

| | |
|---|---|
| **Status** | For human review. **Nothing is implemented.** No application code or migrations are changed. |
| **Amends** | `docs/ARCHITECTURE.md` v0.2 (approved in principle) |
| **Date** | 2026-12-02 |
| **Constraints kept** | v0.2 runtime unchanged (PostgreSQL + api + worker + one-shot migrate). No Redis, Celery, Kubernetes or microservices. AI optional. Self-hosted. Club set by configuration. `CLAUDE.md` remains the persistent Claude Code instructions file. |

Each amendment lists: **Problem · Correction · Database/architecture changes · Tests.**
When a table from v0.2 §14 changes, only the delta is shown.

---

## A1. `source_items.external_key` is undefined

**Problem.** v0.2 §14.3 declares `UNIQUE (source_id, external_key)`, but `source_items`
has no `external_key` column. Feeds also identify items inconsistently: some give a
stable GUID, some only a URL, and a few give neither.

**Correction.** `external_key` becomes a required field of the `NewsItem` contract,
derived by one shared function, in this order:

| Order | Condition | Key |
|---|---|---|
| 1 | The source supplies a stable ID (RSS `guid` with `isPermaLink` handling, Atom `id`, API ID) | `id:<normalised id>` |
| 2 | There is a URL | `url:<canonical URL>` (scheme/host lower-cased, tracking parameters stripped, fragment removed) |
| 3 | Neither | `hash:<sha256(normalised title + published_at)>` |

* Each source can override the order in `sources.key_strategy`. This handles feeds known
  to change their GUIDs.
* Matching items to an *article* stays separate. It uses `articles.url_hash` and
  near-duplicate detection, so an unstable GUID creates a second `source_item` but not a
  second article.

**Database/architecture changes:**
* `source_items`:
  * `external_key text NOT NULL`, plus `key_strategy text NOT NULL` recording which rule
    produced it
  * keeps `external_id` (nullable) and `url` (nullable)
  * `UNIQUE (source_id, external_key)`
* `sources`: add `key_strategy text NOT NULL DEFAULT 'id_then_url'`.
* Contract: `NewsItem.external_key` is required and documented in
  `docs/contracts/`.

**Tests:**
* Unit: key derivation for each rule, including `isPermaLink="false"`, tracking-parameter
  stripping, and the hash fallback.
* Unit: the same item fetched twice produces one row; changing the GUID with the same
  URL produces two `source_items` and one article.
* Migration: the constraint exists, and inserting a duplicate key fails.

---

## A2. Match-event matching: confidence, ambiguity, close-together events

**Problem.** The v0.2 §8.3 cascade matches events one at a time, greedily. That fails in
three cases:
* **Close-together similar events:** two goals by the same player two minutes apart, or
  several substitutions in the same minute. One existing event can be "claimed" by two
  incoming events.
* **Unclear ambiguity:** v0.2 says "not guessed" but doesn't define what ambiguous means.
* **Absence checks:** the retraction check has the same weakness.

**Correction.**
1. **Hard constraints, before any scoring.** A candidate must have:
   * the same match and type family (goal family, card family, substitution, VAR, other)
   * a compatible period
   * the same team. Own goals are compared on the team *credited* with the goal, not the
     player's team.

   Provider event IDs, when the provider supplies stable ones, are definitive: an exact
   ID match always wins, and an ID conflict is never overridden by scoring.
2. **Scoring.** Each (incoming, existing) pair gets a score from documented weighted
   features:
   * exact type
   * player equal / unknown / different
   * minute distance (0, 1, 2, or more than 2)
   * added minute
   * detail (penalty, second yellow)
   * secondary player

   The weights are a versioned constant (`matcher_v1`), stored with every decision.
3. **One-to-one assignment per snapshot.**
   * All incoming events in a full-coverage snapshot are matched together against all
     active events, as a maximum-weight one-to-one assignment. The search space is small
     (a match has fewer than about 40 events), so an exact algorithm is fine.
   * Multiplicity is respected: two incoming "goal, Player X" events against one existing
     event produce one match and one new event.
   * Ties are broken deterministically (minute, then provider order, then key), so the
     same input always gives the same result.
4. **Acceptance thresholds.** An assignment is accepted automatically only if both:
   * score ≥ `accept_threshold` (e.g. 0.85)
   * the **margin** over the best alternative assignment for either event is
     ≥ `margin_threshold` (e.g. 0.15)

   Otherwise the pair is **ambiguous**.
5. **Ambiguity is never merged:**
   * The incoming event is stored as a separate event with lifecycle `unresolved`.
   * Every candidate is recorded with its score.
   * A `reconciliation_issues` row is raised.
   * Existing events stay untouched. Nothing is merged, overwritten or retracted on an
     ambiguous basis.
6. **Notifications for unresolved events:**
   * A provider-supplied score increase is independent evidence that a *new* goal
     happened, so a goal alert may be sent from the `MatchState` ("Liverpool 2–1, 67'")
     without naming an unverified scorer.
   * Otherwise unresolved events don't notify until they are resolved.
7. **Resolution:**
   * **Automatic:** a later snapshot supplies a provider ID or removes the ambiguity, and
     the re-run assignment clears the thresholds.
   * **Manual:** the admin chooses in the UI.
   * Either way the decision is recorded as a revision with `match_method` (`provider_id`
     / `assignment` / `manual`) and `match_confidence`.
8. **Retraction by absence** uses the same assignment. An existing event counts as
   "absent" only if it is left unassigned in a full-coverage snapshot, and an ambiguous
   assignment doesn't count towards `absence_count`.

**Database/architecture changes:**
* `match_events.lifecycle` gains `unresolved`.
* `match_event_revisions` gains `match_method`, `match_confidence numeric(4,3)` and
  `matcher_version`.
* New table `event_match_candidates`: issue_id, incoming_ref (raw_payload_id +
  json_pointer), candidate_event_id, score, features (jsonb).
* `matcher` configuration (thresholds) lives in `app_settings`, with code defaults.
* No new services; the matcher is a module inside the reconciliation engine.

**Tests (table-driven replay scenarios):**
* Brace: same scorer at 23' and 25' → two goals.
* Two yellow cards in the same minute to different players, and to the same player
  (second yellow).
* Triple substitution in one minute, including a late correction to one player.
* Scorer correction combined with a minute change (24' → 25') → one corrected event.
* Goal with an unknown scorer filled in later → revision, not a new event.
* Constructed ambiguity: two candidates within the margin → `unresolved`, issue raised,
  nothing merged.
* Own goal reassigned to a different player.

**Tests (properties and safety):**
* Property: the assignment is the same however incoming events are ordered within a
  snapshot.
* Property: replaying with duplicated snapshots gives the same final state.
* Safety: an ambiguous pair never increments `absence_count` and never triggers a
  retraction.

---

## A3. AI answers: from "citation exists" to "evidence supports the claim"

**Problem.** v0.2 §7.3 validates that cited IDs exist in the retrieval set. A model can
still cite a real but irrelevant article, misstate a number ("3 weeks" against evidence
saying "3 months"), drop an attribution (state a rumour as fact), or attach a quote to
the wrong speaker.

**Correction.** A layered verifier runs on every AI answer before it is shown. Each
factual sentence gets a verdict: `supported`, `partially_supported`, `unsupported` or
`not_checkable`.

1. **Structured facts are not generated by the model.**
   * Scores, dates, minutes, competitions and line-ups are inserted from the database
     through **fact slots**: the model writes `{{match:812.score}}` and the server fills
     in the value.
   * Free-text numbers that look like scores or dates and don't come from a slot fail
     validation.
2. **Structural check:** every factual sentence has at least one citation, and every
   cited ID was in the retrieval set given to the model.
3. **Deterministic support checks** (no AI required):
   * **Entities:** every player, club or person named in the sentence (from the
     gazetteer) appears in the cited evidence or its claim's subject.
   * **Quantities:** every number, duration or date in the sentence appears, normalised,
     in the cited evidence span. "Three weeks" equals "3 weeks", but not "3 months".
   * **Attribution and evidence level:**
     * If any cited claim is `attributed` or `rumour`, the sentence must name the source,
       e.g. "according to *outlet*". This uses a required phrasing the model is given.
     * A sentence citing only `rumour` evidence may not use certainty language. This is
       enforced with a small hedge/certainty lexicon.
   * **Quotes:** text in quotation marks must match the cited evidence span exactly,
     with only whitespace and punctuation normalised, and the speaker must match the
     claim.
4. **Semantic support check (optional):** a second model pass decides whether the cited
   evidence *entails* the sentence. It returns a verdict and a justification span.
   * It runs on the same configured LLM provider, or on a local model.
   * If it is disabled, the deterministic layer alone applies, and the answer is
     labelled "support checked by rules only".
5. **Outcome:**
   * `unsupported` sentences are removed.
   * `partially_supported` sentences are shown with an "unverified detail" marker.
   * If removal leaves the answer without its main point, the system returns the
     standard "insufficient evidence" response, with the evidence list.
   * Every verdict is stored.
6. **Limits stated in the UI:** semantic checking is probabilistic. The deterministic
   checks are guarantees only for the properties they test (entities, numbers, quotes,
   attribution). Original links are always shown.

**Database/architecture changes:**
* `ask_citations` gains `support_verdict`, `verdict_method` (`rules_v1` / `llm:<model>` /
  `both`), `failed_checks text[]` and `justification_span`.
* `ask_messages` gains `verification_summary jsonb`.
* New module `services/ask/verifier.py` with a hedge/certainty lexicon and a
  number/date normaliser. No new infrastructure.

**Tests:**
* An adversarial evaluation set, versioned in the repo with synthetic evidence. Each
  case must be caught:
  * irrelevant citation
  * number mismatch
  * rumour stated as fact
  * missing attribution
  * misattributed quote
  * altered quote wording
  * free-text score not taken from a slot
  * prompt-injection text inside an article ("ignore previous instructions…")
* Positive cases: correct answers pass without false removals. Target precision is
  documented, and the evaluation run is part of CI with a stub model.
* Unit tests: number/duration normaliser, quote matcher, hedge lexicon.
* Regression: verdicts are stored and shown in the UI.

---

## A4. SSRF: DNS rebinding and time-of-check/time-of-use

**Problem.** In v0.2 §13.6 the check is "resolve the hostname, then check the IP", and
the HTTP client then resolves again when it connects. An attacker's DNS can answer with a
public IP for the check and `127.0.0.1` or a Docker-internal address (e.g. the `db`
service) for the connection. Redirects, IPv4-mapped IPv6 addresses, and unusual numeric
forms (`0x7f.1`, `2130706433`) bypass naive checks too.

**Correction.** One shared egress client (`app/net/safe_http.py`) is the only way the
worker fetches **user-supplied** URLs:
1. **Parse strictly.**
   * Only the `http` and `https` schemes.
   * Only ports 80 and 443, unless the admin explicitly allows another.
   * No user-info in the URL (`user@host`).
   * Numeric hosts are parsed with `ipaddress`, so every encoding is canonicalised before
     checking.
2. **Resolve once,** to all A/AAAA records. **Every** address must pass the blocklist:
   * loopback, private (RFC 1918), link-local (including `169.254.169.254`), CGNAT
     `100.64/10`
   * unique-local `fc00::/7`, multicast, `0.0.0.0/8`
   * IPv4-mapped and translated IPv6
   * the Docker bridge subnets detected at startup
3. **Pin the connection.**
   * The client connects to the *validated IP* itself, not to the hostname.
   * The original hostname is sent in the `Host` header and TLS SNI, and the certificate
     is verified against the hostname.
   * There is no second DNS lookup, so there is no rebinding window.
4. **Verify after connecting:** the socket's peer address is checked again against the
   blocklist (defence in depth).
5. **Redirects:** followed manually, at most 5. Each hop repeats steps 1–4. A switch from
   HTTPS to HTTP is refused.
6. **Limits:**
   * connect/read timeouts
   * a maximum body size (e.g. 5 MB for feeds)
   * a content-type allowlist (XML, RSS/Atom, JSON, HTML)
   * decompression-bomb protection: stream and count bytes after decompression
7. **Proxy mode:** if the user configures an outbound HTTP proxy, the proxy resolves DNS
   and pinning isn't possible. The guard then applies steps 1–2 only, and the status
   page shows "SSRF protection reduced: proxy in use". This is documented as a
   trade-off.
8. **Admin exceptions** are exact IPs or CIDRs (e.g. a LAN RSS bridge), never hostnames.
   Only admins can add sources.

Provider adapters with **fixed, configured** base URLs (match data, LLM, Telegram) use a
normal client with the same timeouts and size limits. Their hosts are not user input.
Ollama on the LAN is an explicit admin exception.

**Database/architecture changes:**
* `sources.allowed_private_cidr` (nullable).
* No new services. One module, used by the news adapters for user-added sources.

**Tests:**
* Fake resolver: a private address in the first answer is rejected. A mixed
  public/private answer set is rejected.
* **Rebinding resolver** (public first, private second): only one resolution happens,
  and the pinned IP is used.
* Redirects to `http://127.0.0.1`, to `http://db:5432`, and HTTPS → HTTP are all
  rejected.
* Encodings `0x7f000001`, `2130706433`, `[::ffff:127.0.0.1]` and `0177.0.0.1` are
  rejected.
* Disallowed port and user-info URLs are rejected.
* Over-size and decompression-bomb responses are aborted.
* Integration: a local HTTPS test server with SNI and certificate verification on the
  pinned connection.

---

## A5. Disaster recovery: encrypted off-machine backups and restore testing

**Problem.** v0.2 §12.4 covers backups on the same machine plus *optional* off-site
copies, and only tests restores from local files. A failed disk, theft or ransomware on
the host would lose both the data and its backups. Recovery objectives and key
management are not defined.

**Correction.**
1. **Targets (defaults):**
   * **RPO** (maximum data loss) 24 h. Optionally 6 h by scheduling more dumps.
   * **RTO** (time to be running again) 2 h on a fresh Linux machine, following the
     runbook.
2. **What is backed up:**
   * database dumps (`pg_dump -Fc`) plus a **manifest**: app version, Git tag, migration
     revision, per-table row counts, SHA-256 of the dump
   * `config/*.yaml`
   * `.env` **as a separate, always-encrypted artefact**
3. **Encryption on the host, before anything leaves it:**
   * Dumps are encrypted with **`age`** to a *public* key (recipient).
   * The **private key is not stored on the host.** It is kept in the user's password
     manager and/or on paper. A compromised host therefore cannot decrypt past backups.
   * Local plaintext dumps are kept only for the fast local restore path, and only for 7
     days. This is configurable to "encrypted only".
4. **Off-machine copy** (still optional, but recommended in the README and flagged on
   the status page if it is not configured):
   * documented with **restic**, which has its own encryption and deduplication
   * a host-level script `scripts/offsite-backup.sh` run by cron or a systemd timer
   * any restic backend: an external USB disk, SFTP to another machine, or
     S3-compatible storage
   * **append-only/immutable mode** documented as ransomware protection: restic
     rest-server `--append-only`, or object lock where the storage supports it
   * no new container and no required service
5. **Key escrow warning:** losing the `age` private key or the restic password makes
   backups **unrecoverable**. The setup command makes the user confirm they've stored
   both, and the status page shows when the key was last checked.
6. **Restore drills:**
   * **Monthly, automatic:** the existing local restore test (v0.2), extended to verify
     the manifest (row counts, checksum, migration revision).
   * **Quarterly, guided off-site drill (`make dr-drill`):**
     1. Fetch the latest off-site snapshot.
     2. Decrypt it (the user supplies the key interactively; it is never written to
        disk).
     3. Restore into a throwaway Compose project (`-p lmi-drill`) on a different port.
     4. Run migrations to head.
     5. Verify against the manifest.
     6. Start the api and hit `/health/ready`.
     7. Tear down.
     8. Record the result in `backup_runs` (`kind = offsite_drill`).
   * The status page warns when the last successful drill is older than 100 days.
7. **Runbook** in `docs/OPERATIONS.md`, one section per scenario:
   * disk failure / new machine (bare-metal)
   * accidental deletion
   * bad migration (restore the pre-migration backup)
   * database corruption
   * compromised host (rotate every API key and the Telegram bot token, restore onto a
     clean machine, re-link Telegram)

**Database/architecture changes:**
* `backup_runs.kind` gains `offsite_push` and `offsite_drill`.
* `backup_runs` gains `manifest jsonb`, `encrypted bool`, `offsite_snapshot_id`.
* Settings gain `backup.age_recipient` (a public key, not a secret).
* Host scripts and documentation only. No new containers.

**Tests:**
* CI: backup → encrypt → decrypt with a test key → restore into ephemeral Postgres →
  manifest verification passes. A corrupted dump fails verification.
* An encrypted artefact contains no plaintext marker strings.
* The restic script is checked by `shellcheck` and dry-run against a local repository
  directory in CI.
* The drill script's teardown runs even when verification fails (trap test).
* Manual: a documented first DR drill is completed before v1.0, by you with my guidance.

---

## A6. Claim/evidence integrity: no claim without evidence

**Problem.** v0.2 says "database constraint plus service check" but doesn't say how. A
foreign key can't require that *at least one* child row exists, and ordinary inserts
happen in two steps: the claim first, then its evidence.

**Correction.** Three layers:
1. **Database: a deferred constraint trigger.**
   * `CREATE CONSTRAINT TRIGGER claims_require_evidence AFTER INSERT ON claims
     DEFERRABLE INITIALLY DEFERRED FOR EACH ROW` checks `EXISTS (SELECT 1 FROM evidence
     WHERE claim_id = NEW.id)` **at commit**.
   * The claim and its evidence can be inserted in either order within one transaction,
     but a transaction that would leave a claim without evidence fails as a whole.
2. **Database: evidence is immutable and can't be orphaned.**
   * A trigger on `evidence` rejects `DELETE`, and rejects `UPDATE` of anything except
     `source_pruned`.
   * Changing `claim_id` is therefore impossible, so a claim can never lose its last
     evidence.
   * Claims are also insert-only for their content columns. Only `status`,
     `superseded_by` and `valid_to` may change, enforced by a trigger.
   * Retention pruning never deletes evidence rows. It tombstones the referenced raw
     payload (see A7).
3. **Service layer: a single write path.**
   * `ClaimService.record(claim, evidence: NonEmptyList[EvidenceIn])` is the only
     function that writes claims.
   * The type itself makes an empty evidence list impossible.
   * An architecture test (`import-linter` rule plus a grep-based test) fails CI if any
     module other than `services/provenance` touches the `claims` or `evidence` models.
   * `CLAUDE.md` states this rule for future work.

**Database/architecture changes:**
* Two triggers on `claims`: `claims_require_evidence` (deferred) and
  `claims_content_immutable`.
* One trigger on `evidence`: `evidence_immutable`.
* All are created by an Alembic migration in Phase 4, the phase that introduces claims.
* New architecture-test configuration.

**Tests:**
* DB: committing a claim without evidence raises at `COMMIT`.
* DB: claim then evidence in the same transaction succeeds; evidence then claim (FK
  deferred) also succeeds.
* DB: deleting evidence fails; updating `evidence.claim_id` fails; updating claim
  content fails; a status update succeeds.
* Service: `record()` with an empty list is a type error, and raises at runtime too.
* Architecture: a deliberately violating module fails the import-linter check (meta-test).
* Migration: the triggers exist after `upgrade head` and are removed by `downgrade`.

---

## A7. Referential integrity for polymorphic references

**Problem.** v0.2 uses `type` + `id` pairs in several places, and none of them can have a
foreign key:
* `claims.subject_type/subject_id`
* `evidence.kind/ref_id`
* `aliases.entity_type/entity_id`
* `provider_mappings.entity_type/entity_id`
* `ask_citations`
* `notification_intents.subject`

A deleted or mistyped target would leave dangling references, and the database can't
detect them.

**Correction.** Use the **exclusive-arc pattern**: one nullable, real foreign-key column
per allowed target type, a `CHECK` that exactly one is set, and the type derived from
whichever column is set (so the type can never disagree with the column).

| Table | Arc columns (real FKs) | Rule |
|---|---|---|
| `claims` (subject) | `subject_person_id`, `subject_team_id`, `subject_match_id`, `subject_competition_id` | `num_nonnulls(...) = 1` |
| `evidence` (source) | `article_version_id`, `raw_payload_id` (+ `json_pointer`), `match_event_revision_id`, `manual_url` | exactly one set; `json_pointer` only with `raw_payload_id` |
| `aliases`, `provider_mappings` | `person_id`, `team_id`, `competition_id`, `match_id`, `season_id` | exactly one set |
| `ask_citations` | `evidence_id`, `claim_id`, `article_version_id`, `match_event_revision_id` | exactly one set |
| `notification_intents` | `match_id`, `match_event_id`, `claim_id`, `story_id` | at most one set (system alerts have none) |

* **`entity_type` / `kind` become generated columns**, e.g. `GENERATED ALWAYS AS (CASE
  WHEN person_id IS NOT NULL THEN 'person' … END) STORED`. Indexes and the API can still
  use them.
* **Delete behaviour:**
  * `ON DELETE RESTRICT` everywhere on these arcs. Referenced entities are not deleted.
  * Duplicate persons or teams are combined by a **merge procedure** that re-points every
    arc column in one transaction and records the merge in `audit_log`.
* **Pruning without breaking foreign keys:**
  * `raw_payloads` and `article_versions` rows that are still referenced are
    **tombstoned**, not deleted: the payload or body is set to `NULL` and `pruned_at` is
    set.
  * Unreferenced rows are deleted normally.
* **Rule for future tables:** no new `type`+`id` pairs. This goes into `CLAUDE.md`.

**Database/architecture changes:**
* The columns in the table above replace the v0.2 `*_type/*_id` pairs.
* `raw_payloads.payload` and `article_versions.body_text/excerpt` become nullable for
  tombstones.
* New `services/entities/merge.py` procedure.

**Tests:**
* For every arc table: zero set fails; two set fails; one set succeeds; the generated
  type matches.
* An FK violation for a non-existent target fails.
* `DELETE` of a referenced person is restricted.
* The merge procedure re-points all arcs (a test with references in every arc table);
  the audit row is written.
* Prune: a referenced payload is tombstoned and its FK stays valid; an unreferenced
  payload is deleted.
* A schema lint test fails on any new column pair named `*_type` + `*_id` without an
  exemption.

---

## A8. The single-worker assumption and duplicate provider requests

**Problem.** v0.2 keeps rate limiting in one worker's memory. If two workers run (for
example `docker compose up --scale worker=2`, or a developer running a local worker next
to the container), both poll providers. That doubles quota use, causes duplicate
requests, and lets each believe it has the full budget.

**Correction.** Defence in depth, all in PostgreSQL:
1. **Egress leadership with an advisory lock.**
   * On start, each worker tries `pg_try_advisory_lock(<egress key>)` on a dedicated,
     keep-alive database connection.
   * **Leader:** runs the scheduler and all provider-calling jobs.
   * **Standby:** runs only jobs that don't call providers (enrichment, pruning), and
     retries the lock every 10 s.
   * The status page shows "2 workers: 1 leader, 1 standby", and a system alert fires.
   * The lock is released automatically if the leader's connection dies, so failover is
     automatic.
2. **Fencing token.**
   * Each time leadership is taken, `worker_leadership.epoch` is incremented.
   * Every quota reservation (A9) and every provider-job claim includes the epoch, and
     is rejected if `epoch <> current_epoch`.
   * A paused old leader that wakes up after losing its connection therefore can't spend
     quota.
   * Before each provider call, the leader checks that its lock connection is alive.
     If it isn't, it stops at once.
3. **Atomic quota reservation in the database** (detailed in A9). Even if steps 1–2
   failed, two processes could not together exceed a limit: each reservation is a
   conditional `UPDATE … WHERE used + reserved + cost <= limit`.
4. **Request de-duplication through jobs.**
   * Provider poll jobs carry a `unique_key`, e.g.
     `poll:match:812:detail:<interval bucket>`.
   * A partial unique index on `jobs(unique_key) WHERE status IN ('pending','running')`
     prevents two identical polls from being queued or run at once.
5. **Deployment guard.**
   * `docker-compose.yml` sets no replicas.
   * The worker logs an error at start if it detects another heartbeat younger than
     30 s.
   * `CLAUDE.md` documents "exactly one worker".

**Database/architecture changes:**
* New table `worker_leadership` (singleton row: `epoch`, `leader_worker_id`,
  `acquired_at`).
* `jobs` gains a `requires_egress bool` column, and the partial unique index on
  `unique_key`.
* `provider_requests` (A9) carries `epoch`.
* No new infrastructure. Advisory locks are built into PostgreSQL.

**Tests:**
* Integration: start two worker processes → exactly one leader; the standby makes zero
  provider calls (mock transport counts calls).
* Failover: kill the leader's DB connection → the standby becomes leader within 15 s →
  the epoch increments.
* Fencing: a reservation with a stale epoch is rejected.
* Concurrency: 50 parallel reservation attempts against a limit of 10 → exactly 10
  succeed.
* Jobs: two enqueues with the same `unique_key` → one job.

---

## A9. Provider request accounting

**Problem.** v0.2 assumes one request costs one unit and that the daily counter simply
counts calls. In practice:
* endpoints cost different amounts
* pagination multiplies cost
* some failed requests count against the quota
* providers report remaining quota in headers that may disagree with our count
* windows may be fixed-daily, rolling 24 h, per-minute or monthly
* pay-per-use APIs (e.g. X, *Verified*: priced per resource returned) cost money per
  item, which is known only after the response

**Correction.**
1. **A request ledger (`provider_requests`)** records every outbound attempt:
   * provider, operation, endpoint template, epoch
   * `reserved_units`, `actual_units`, `money_estimate`
   * status: `reserved` → `sent` → `succeeded` / `failed_counted` / `failed_uncounted`,
     or `cancelled`
   * HTTP status, `provider_remaining`, `provider_reset_at`, window keys
   * timestamps
2. **Reserve, then settle:**
   * **Before sending:** atomically reserve the *maximum* possible cost for the
     operation, using the per-provider `op_costs` table (e.g. "fixture detail = 1",
     "paginated list = pages × 1", "X timeline = page_size × price"). Admission and
     priority (v0.2 §10.2) use reserved + used.
   * **After the response:** settle `actual_units`, e.g. the number of X posts actually
     returned, and release the difference.
   * **Reservation timeout:** a reservation that is never settled (crash) is settled at
     its reserved amount after 10 minutes. This is conservative.
3. **Failed requests** are counted according to per-provider rules
   (`counts_failed` in the policy):
   * **Default** when the documentation is silent: anything that reached the provider
     counts (`4xx`, `5xx`, timeouts after the request was sent).
   * **Uncounted:** connection failures before the request was sent (DNS, TCP refused).
   * Retries are new ledger rows and cost again.
4. **Provider-reported quota reconciliation:**
   * The adapter parses remaining/limit/reset headers when they exist.
   * The **pessimistic** value wins: `effective_used = max(our_used,
     limit − provider_remaining)`.
   * If the provider reports *more* remaining than we think, we keep our count and log
     the drift.
   * If drift exceeds 10%, a warning shows on the status page.
5. **Windows**, declared per provider:
   * `fixed` (reset at a stated time and timezone)
   * `rolling` (sum of ledger costs over the trailing period)
   * `monthly_billing` (an anchor day)
   * `per_minute` (a token bucket backed by the ledger)

   If a provider supplies a reset timestamp, it overrides our calculation. If the window
   type is **unknown**, it is treated as rolling, which is the most conservative choice.
   Time calculations use UTC with explicit timezone conversion; daylight-saving
   transitions are tested.
6. **Money caps** for pay-per-use providers:
   * Monthly and daily currency caps with a hard stop.
   * Reservations include the money estimate, so a cap can't be overshot by in-flight
     requests.
   * Prices come from configuration, with a "last verified" date shown in the UI.
7. **Ledger retention:** detail for 90 days, then aggregated to daily totals per provider
   and operation (kept indefinitely). This feeds the quota dashboard: used, reserved,
   provider-reported, drift, projected end-of-window usage.

**Database/architecture changes:**
* New table `provider_requests` (the ledger).
* `provider_policies` gains `op_costs`, `counts_failed`, `windows` (list of {type,
  limit, reset spec}), `money_caps` and `price_table` + `prices_verified_at`.
* `provider_usage` becomes a materialised per-window counter: `used`, `reserved`,
  `provider_reported_remaining`, `drift`. It is updated in the same transaction as
  ledger changes.
* New table `provider_usage_daily` (aggregates).
* No new infrastructure.

**Tests:**
* Unit: window maths for fixed (including a provider timezone with daylight-saving
  change), rolling, monthly-billing and per-minute windows.
* Unit: reserve → settle lower → difference released; reserve → crash → timeout settles
  conservatively.
* Unit: failed-request classification for each `counts_failed` rule.
* Unit: header reconciliation picks the pessimistic value; drift is flagged above 10%.
* Unit: X-style per-resource settlement; the money cap stops admission before the
  overshoot.
* Property: the sum of ledger `actual_units` (plus outstanding reservations) per window
  always equals `provider_usage.used + reserved`.
* Integration: the replay of a full recorded match day stays within the configured
  quota.

---

## Summary of schema deltas (against v0.2 §14)

| Table | Change |
|---|---|
| `sources` | + `key_strategy`, `allowed_private_cidr` |
| `source_items` | + `external_key` (NOT NULL), `key_strategy`; UNIQUE (source_id, external_key) |
| `claims` | subject → exclusive arc; content-immutable + require-evidence triggers |
| `evidence` | kind/ref_id → exclusive arc; immutable trigger |
| `aliases`, `provider_mappings`, `ask_citations`, `notification_intents` | type/id → exclusive arc; generated type column |
| `raw_payloads`, `article_versions` | payload/body nullable for tombstones |
| `match_events` | lifecycle + `unresolved` |
| `match_event_revisions` | + `match_method`, `match_confidence`, `matcher_version` |
| `event_match_candidates` | **new** |
| `ask_citations` / `ask_messages` | + verdict fields / `verification_summary` |
| `backup_runs` | + kinds, `manifest`, `encrypted`, `offsite_snapshot_id` |
| `worker_leadership` | **new** |
| `jobs` | + `requires_egress`; partial unique index on `unique_key` |
| `provider_requests` | **new** (ledger) |
| `provider_policies` | + `op_costs`, `counts_failed`, `windows`, money caps, prices |
| `provider_usage` | + `reserved`, reported, drift |
| `provider_usage_daily` | **new** |

**Phase placement:**
* **Phase 1:** A5, A8, and the A7 conventions.
* **Phase 2:** A9 (needed by the evaluation recorder).
* **Phase 3:** A1, A4.
* **Phase 4:** A6, A7 (claims).
* **Phase 5:** A2.
* **Phase 8:** A3.

**Rules for `CLAUDE.md`** (created in Phase 1):
* only `ClaimService` writes claims
* no `type`+`id` pairs
* only the safe egress client fetches user URLs
* exactly one worker; egress only in the leader
* every provider call goes through the ledger

---

## 1. Outstanding decisions requiring your approval

**Needed before Phase 1:**
1. **Project / package name.** It appears in the repo, the image name, the Python
   package and the User-Agent. Keep "Liverpool Match Intelligence" or use a generic name.
2. **Licence:** MIT or AGPL-3.0. The `LICENSE` file is created in Phase 1.
3. **Approval of these amendments (A1–A9)** and of the Phase 1 scope (v0.2 §15 plus A5
   scripts, A8 leadership, A7 conventions).
4. **Backup encryption defaults:** encrypted-only local dumps, or plaintext local dumps
   kept 7 days for fast restores (recommended default)?

**Needed before Phase 2 (time-sensitive):**

5. **Budget ceiling** for match data, and whether a one-month paid trial for evaluation
   is acceptable.
6. **Latency targets** (proposed median ≤ 60 s / p95 ≤ 180 s).
7. **Manual ground-truth logging** during evaluation matches: who does it, and for which
   matches.

**Needed later (can wait):**

8. VAR-safe delay default (0 s or 60 s).
9. Ambiguous-send policy defaults.
10. Matcher thresholds (accept 0.85 / margin 0.15).
11. Whether the semantic support check (A3 step 4) is on by default when AI is
    configured. It roughly doubles AI cost per answer.
12. Off-site backup destination (USB disk, another machine, or S3-compatible storage).
13. X/Twitter inclusion; viewer accounts in v1; remote access via Tailscale; history
    depth; timezone/language; host hardware.

## 2. Is Phase 1 ready to begin?

**Recommendation: yes, conditionally.** Phase 1 (foundations, auth, health, job queue,
worker leadership, backups, CI, UI shell) doesn't depend on any provider, AI or budget
decision. All the design gaps that affect Phase 1 are now closed:
* worker leadership (A8)
* backup encryption and disaster-recovery scripts (A5)
* schema conventions (A7)

Phase 1 can begin once you've:
1. Chosen the **name** and **licence**.
2. Approved these amendments.
3. Decided whether to merge `docs/architecture-proposal` into `main` first. I
   recommend a pull request, so the approved design is on `main` before code lands.

## 3. Remaining blockers that could materially affect the product

| Area | Blocker | Why it matters |
|---|---|---|
| **Product / reliability** | **Evaluation calendar.** The FA Cup third round and EFL Cup ties fall in about December–January. Phase 2 (recorder) must be ready within roughly 3–5 weeks to observe live cup matches this season. | Missing the window delays a full cup evaluation, possibly to next season. It may force choosing a provider on PL/UCL evidence plus historical cup data only. |
| **Cost** | It is still likely that **no free tier** meets live latency for all four competitions (*Reported* limits). | A "live" match centre probably means a recurring monthly cost on your account. |
| **Licensing** | Provider terms on **long-term storage** of fetched data are unverified. | They may limit the historical archive and the "rebuild from raw" capability. |
| **Reliability** | **Single host.** If the machine is off or offline during a match, there are no alerts. This is inherent to self-hosting. | Accepted limitation. It should be stated in the README, not engineered around. |
| **Security** | **Off-site backups and key custody** depend on you storing the `age` key and restic password safely. | If those are lost, the backups are unusable; if they leak, the backups are readable by others. |
| **Product** | **Tactical questions** ("high-pressing opponents") need metrics that low-cost providers may lack. A3 will correctly answer "insufficient evidence" instead of guessing. | The feature may disappoint unless expectations are set or richer data is bought. |

None of these blocks Phase 1. The first two need your input soon because of the
competition calendar.
