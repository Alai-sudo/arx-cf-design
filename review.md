# Review: arx-cf design (2026-06-10)

**Reviewer**: context-free architecture review (SOP step 6, test plan item 4)
**Files reviewed**: design.md, platform-facts.md, cross-checked read-only against crates/arx-web/src/router.rs, crates/arx-bridge/src/ (ws.rs, token.rs, main.rs, managed.rs, files.rs, config.rs), and migrations/postgres/*.sql.

## Verdict

The core thesis (governance plane mandatory, runtime plane optional) is sound and well-argued, the platform mapping is honest — every platform behavior the design relies on is supported by the fact sheet, and the one risky path (hostname-binding WS) is explicitly avoided. The cost arithmetic checks out to the cent. But the doc is not approvable as-is: it has one internal contradiction about the audit/event-log source of truth, and the "bridge kept as-is, only the dial target changes" claim is contradicted by the bridge's actual code, which has a substantial HTTP callback surface the design never accounts for. Three blockers, ten should-fixes, six nits.

## BLOCKERS

### B1. Audit/event-log SOT is contradictory between Plane 1 and Plane 2

Plane 1 says: "Audit: /audit/*, append-only D1 table." Session SOT says: "Client-visible conversation + governance event log: SOT = AgentDO storage (with D1 for cross-agent queries) ... it is also what the audit trail is built on." These cannot both be true. Either the D1 audit table is the SOT (then the DO event log is a cache and the design must say how DO events reach D1), or DO storage is the SOT (then /audit/* reads are eventually-consistent projections and the dual-write divergence problem must be designed). "With D1 for cross-agent queries" is a dual-write hand-wave with no ordering, idempotency, or reconciliation story — for an audit trail, that's disqualifying. Fix: pick one writer. The clean pattern: DO storage is SOT, DO keeps an outbox cursor, an alarm drains the outbox to D1 idempotently (event ids as PKs), /audit/* documents its staleness bound. Also say explicitly which tables exist in D1 and which only in DO storage.

### B2. "Bridge kept as-is, only its WS dial target changes" is false — the HTTP callback surface is unaccounted for

The actual bridge code disagrees. Beyond the WS, the bridge derives an HTTP base from the WS URL (BridgeConfig::ws_to_http_base, main.rs:230) and calls: POST /api/agents/sandbox-bootstrap (fetches per-agent credentials and JWTs); POST /api/conversations/:id/blobs (content-addressed file upload during turns); GET /bridge/me/talents/{name}/archive, /bridge/me/memory/download; plus a token refresh loop (token.rs) that exits the bridge with code 10 if refresh fails. The per-instance secret covers only the WS handshake. The design says nothing about: (a) what bearer token the bridge presents on these HTTP calls, (b) who serves these routes, (c) whether the token-refresh loop still runs. Fix: add a "bridge-facing API" subsection enumerating every HTTP route the bridge calls, its server-side owner, and its auth token lineage from the per-instance secret.

### B3. Scoped-memory and file delivery into the container has no mechanism

In Rust arx, scoped memory is mounted into the oasis as files ("mounted on every oasis pod under ~/.<engine>/memory/"). Cloudflare Containers have no mount mechanism. So the entire memory-scope feature needs a materialize-on-boot + write-back-sync design in the bridge that does not exist today and is not described in the doc. "→ R2" is a storage answer to a filesystem question. Fix: design the bridge-side memory materialization (download on container start, sync-back rules, conflict rules), and move it into an explicit milestone — it's silently load-bearing for M2's e2e if the tulpa has any memory, and for M4 talent delivery.

## SHOULD-FIX

### S1. Snapshot durability: no atomicity story for the R2 upload itself
SIGKILL mid-upload of the snapshot tar to a fixed R2 key destroys the last good snapshot. Two containers briefly alive for the same agent → two snapshot writers, last-writer-wins with the older session. Fix: generation-suffixed keys (or R2 multipart, atomic at complete), promote only after success, retain N generations; scope the per-instance secret to one container generation.

### S2. The snapshot covers the wrong directory set
The claude-code session transcript references workspace files on the ephemeral disk that are not snapshotted. After restore + --resume, the engine believes files exist that don't — silent mid-task confusion, not engine_startup_failed. Fix: include the workspace in the snapshot (size-bounded) or state workspace-ephemeral-by-contract and tell the engine on resume. Also: snapshotting a live dir mid-turn produces torn JSONL inside the tar; the fresh-session fallback absorbs it, but say so.

### S3. DO storage is capped at 10 GB and the event log is unbounded
Rust arx hash-partitioned exactly these tables (migrations 010/012, 32 partitions) because conversation/activity volume is the scale problem. Fix: event-log retention/compaction design (roll segments older than X to R2, keep an index in DO storage) before M3.

### S4. Plane-2 client auth is unspecified
Who validates the client's JWT, where scope/RBAC checks run, how an app-token's reach is limited to its own application's agents. Fix: Worker validates JWT + application/scope claims against D1 before resolving the DO id; DO id derivation must include the application id or be checked against it.

### S5. Public wss:// endpoint is an abuse/billing vector with no rate-limiting section
Each WS attempt is a billable DO request and can wake hibernating DOs (incoming WS messages billed 20:1). No rate-limiting/abuse/anti-enumeration section; also /auth/* brute force. Fix: verify the per-instance secret in the Worker (constant-time) before touching the DO; unguessable agent-instance ids; WAF/rate-limit rules as defense in depth.

### S6. Credential blast radius inside the container
Container env holds the bridge secret and engine API key; engine executes arbitrary tool code that can read env. Require per-tulpa/per-app engine keys so exfiltration burns one tenant's key, not the node's. Open question 4 (credentials encryption at rest) is sequenced wrong — the schema lands in M0; the envelope-key decision is needed at M0, not "open."

### S7. M1's "falsifiable test" has no failure criterion
"Net win" is undefined, so the test cannot fail. Fix: pre-commit measurable criteria (PP-CF deletes its own identity+memory persistence paths; auth round-trip p95 from PP-CF regions < X ms — forcing the D1 write-region question to a decision before M1 is judged; integration effort ≤ N days).

### S8. M2's e2e test can pass while the product is broken
M2 ships chat e2e before M3 ships snapshot/restore; with ephemeral disk every M2 agent loses its engine session on every idle gap. Fix: M2's browser test must include a sleep→wake→second-message cycle with the documented expectation (fresh session + context replay) asserted, so M3 has a falsifiable before/after.

### S9. The hibernation economics conflate two different WebSockets
When an agent is idle, the container is asleep — no bridge process, no bridge WS to hibernate. Hibernation's benefit applies to idle client connections, not idle agents. The conclusion survives via container sleep, but the stated mechanism is wrong, and it matters: the DO must treat bridge-WS-absence as the normal idle state and lazily start the container on the next client message. Rewrite the sentence.

### S10. Missing sections
Observability (logging/tracing/metrics, correlation-id design for DO+container turns); deploy/rollback (wrangler versioned deploys, DO class migration rules, D1 post-baseline migration tooling, D1 Time Travel/backup); data retention (append-only D1 audit table grows unbounded against the 10 GB cap).

## NITS

1. "33 migrations" — the directory contains 31 files; 022 and 023 don't exist. (The 030–033 scopes-RBAC attribution is accurate.)
2. Schema-port realities for M0: no triggers/functions to port; partial indexes port fine; BYTEA→BLOB, JSONB→TEXT+JSON1 fine. Real items: (a) 71 uses of TIMESTAMPTZ — and migration 032 exists because naive timestamps bit this team once already; the baseline must mandate one canonical representation; (b) hash-partitioned tables (010/012) have no SQLite equivalent — fine only because per B1 they shouldn't be in D1 at all; the baseline must say so.
3. Bridge token in the WS query string (ws.rs:31): query strings get logged at edges. Since the handshake is being touched anyway (bridge-proto/2), move the secret to a header or first auth frame.
4. "5–10× cheaper": scenario B ($90) vs $300–600 baseline is 3.3–6.7×; scenario A is 60×+. The multiplier as stated matches neither scenario.
5. Cost model omits DO-side costs for active turns (requests, 20:1 WS messages, non-hibernating duration, storage-write rows during token streaming). Likely single-digit dollars at scenario-B scale, but the model presents container costs as the total.
6. Cold-start budget should state a snapshot size bound — R2 restore of a months-old multi-hundred-MB session dir can dominate. (Fact-sheet free allowances aren't netted out of B/C — conservative, fine.)

## Confirmations

Platform dependence: every behavior relied on is in the fact sheet; the unverified hostname-binding WS path is explicitly not used. Cost arithmetic recomputes exactly. Concurrency gate consistent. Milestone order sensible; PP-CF integration before Plane 2 is the right kill-switch placement (subject to S7/S8). The engine_startup_failed fallback claim is consistent with managed.rs. The Plane-1 domain list + deferred list together accurately cover router.rs; nothing governance-critical silently dropped.

**Bottom line**: approve after B1–B3 are resolved in the doc (B1 needs a decision, B2 and B3 need design sections, none threatens the two-plane thesis itself), with S1–S10 either fixed in this doc or explicitly assigned to a milestone.
