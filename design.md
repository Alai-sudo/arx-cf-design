# arx-cf — Two-Plane HAN Node on Cloudflare

- **Status**: draft v2 (review findings addressed; awaiting design approval)
- **Date**: 2026-06-10 (UTC)
- **Branch**: `docs/arx-cf-design` (this doc only; implementation lands in a new repo)
- **Review**: `review.md` in this directory (3 blockers + 10 should-fixes, all addressed below or assigned to a milestone)

## Goal

Build **arx-cf**: a second implementation of the HAN node, in TypeScript on the
Cloudflare stack, positioned as an **agent governance layer for the
applications it manages**. It deliberately gives up the self-managed sandbox
runtime (cubesandbox / PVM micro-VMs) in exchange for zero-ops deployment,
scale-to-zero economics, and a "one `wrangler deploy` = one HAN node"
distribution story.

The existing Rust arx (EKS / cubesandbox) is **not** replaced. The HAN
protocol is the abstraction layer; arx (Rust, heavy self-managed runtime) and
arx-cf (TS, Cloudflare-managed runtime) are sibling node implementations.
This keeps the "don't couple application code to a specific cloud vendor"
principle intact at the right altitude: the protocol is vendor-neutral, each
node implementation may be vendor-specific.

### Why two planes

Evidence from our own stack: PP started on arx (PP-EKS), then PP-CF migrated
to an app-owned agent loop because the product needed to own conversation
shape, tool design, typed signals, and turn semantics. Apps whose agents are
*features* will always want runtime ownership; forcing a runtime middle layer
on them produces glue, contract friction, and eventually exodus. What apps
*do* want from a node is governance: identity, cross-app memory, authz,
audit, quota.

Conversely, *user-entity* agents (Tulpas that persist across apps,
marketplace `.tulpa` bundles, third-party light apps with no agent infra)
need a managed runtime — they cannot live inside any single app.

Therefore arx-cf has **two planes with different binding strength**:

1. **Governance plane (mandatory for HAN membership)** — identity, tulpa
   registry, scoped memory, RBAC, audit, quotas. Pure API. Thin, stable.
   Apps integrate it without surrendering any product control.
2. **Runtime plane (optional managed service)** — agent-in-sandbox on
   Cloudflare Containers, with the existing Rust `arx-bridge` retained
   inside the container. Serves user-entity tulpas and apps that don't want
   to build agent infrastructure. It is a *service the node sells*, not a
   *toll gate between apps and their agents*.

## Architecture

### Component map

| arx (Rust, today) | arx-cf | Notes |
|---|---|---|
| `arx-web` (Axum HTTP/SSE/WS, 12.5K loc) | Workers (Hono) + per-agent Durable Object | IO-bound orchestration; edge latency improves |
| Aurora Postgres (31 migrations) | **D1** (SQLite) for governance metadata; **DO storage** for runtime event logs (see Data placement) | Chosen over Hyperdrive→Aurora: node self-containment beats Postgres semantics for governance metadata |
| Valkey/Redis: presence keys, cross-replica claim, session registry, streams | **Durable Objects** | The per-agent DO *is* the actor arx hand-builds with Redis presence + Lua. Cross-replica routing problem ceases to exist: routing = DO id |
| `arx-oasis`: k8s_provider, cube provider, pool, port_allocator, tenant_provisioner (7.7K loc) | **Deleted** — replaced by Cloudflare `Container` class (a DO subclass) | Each agent's DO owns its container lifecycle natively |
| Warm pool v2 (quota/request tables, refill loop) | **Deleted** — scale-to-zero + platform cold start | Cold start ≈ container boot + engine boot + snapshot restore; see Performance |
| Reaper / orphan sweeper / health monitor loops | DO alarms + Cron Triggers | Mostly subsumed by container `sleepAfter` |
| `arx-bridge` (Rust, 3.6K loc; resume-race fixes, self-update) | **Rust crate retained**, amd64 build in the container image. Changes: WS dial target + auth handshake (`bridge-proto/2`), HTTP callback base re-pointed to the Worker (see Bridge-facing API) | Bridge logic (process supervision, resume fallback, blob upload, token refresh) ports intact; transport endpoints and token lineage change |
| Engine (claude-code CLI) in oasis | Same, in container (**agent-in-sandbox**) | Faithful to the Tulpa+Engine-in-Oasis model; PP-CF's pre-cutover gotchas (root flag, settings.json pre-bake, token forward) are documented and reusable |
| EFS/S3 mounted file surface (scoped memory, talents, workspace) | **R2 + bridge materialization protocol** (see Memory & file materialization) | Containers have no mounts; files are materialized on boot and synced back by the bridge |
| ALB/NLB + EKS ingress | Workers routes | — |

### Data placement (one writer per datum)

- **D1 (governance SOT)**: users, auth, applications, scopes,
  scope_members, tulpas (+versions), talents metadata, credentials
  (encrypted), quotas, **governance audit** (API-originated actions:
  auth events, scope changes, app admin — written synchronously by the
  Worker that performed the action).
- **AgentDO storage (runtime SOT)**: per-agent conversation transcript,
  activity/event log, turn state, snapshot generation pointers. The
  Rust schema's hash-partitioned conversation tables (migrations
  010/012) are **not** ported to D1 — partitioning existed to absorb
  exactly this volume, which now lives per-agent in DOs.
- **DO → D1 projection (outbox)**: each AgentDO keeps an outbox cursor;
  a DO alarm drains runtime events that governance queries need
  (turn summaries, audit-relevant agent actions) into D1 idempotently
  (event ULIDs as primary keys, INSERT OR IGNORE). `/audit/*` over
  runtime events is therefore an eventually-consistent projection with
  a documented staleness bound (target: < 60 s); the DO event log is
  authoritative.
- **R2**: session snapshots (generation-keyed), memory blobs, talent
  archives, event-log cold segments (see retention).
- **Timestamps**: one canonical representation everywhere — **INTEGER
  epoch milliseconds, UTC** (SQLite has no tz-aware type; migration 032
  exists because naive timestamps already bit us once).

### Plane 1 — Governance (mandatory)

API domains ported from today's `arx-web` surface, TS/Hono on Workers:

- **Identity & auth**: `/auth/*` (register, login, refresh, app-token,
  oauth-login, JWKS at `/.well-known/jwks.json`), `/tokens/issue-for-user`.
  Same JWT scheme so existing SDK consumers (PP `arx-client`) port cleanly.
- **Applications**: `/applications/*` incl. quotas, audit, enable/disable,
  secret rotation, app-user grants.
- **Scopes RBAC** (migration `030–033` schema): `scopes` (org/workspace tree
  via `parent_id`), `scope_members` (polymorphic `member_type` user|agent),
  `/scopes` management API, typed extractors → TS middleware equivalents.
- **Memory**: global / tulpa / task / task-group memory routes, scoped-memory
  enforcement, `/memory/search`, `/memory/promote`, memory blobs (R2-backed).
- **Tulpa registry**: `/tulpas` CRUD, versions/resolve, status/heartbeat,
  bundle import/export/validate (`.tulpa` single-file bundle — this is where
  the deferred bundle design lands naturally).
- **Talents**: `/talents` CRUD + archives (R2-backed).
- **Audit**: `/audit/*` — governance audit direct from D1; runtime-event
  audit via the DO outbox projection (staleness bound documented above).
- **Credentials**: `/credentials/*` (engine API keys etc.). **Encryption at
  rest decided at M0** (not open): per-application envelope keys, wrapped by
  a node master key held in Workers Secrets; D1 stores ciphertext only.
  Engine keys are **per-tulpa or per-application — never a node-wide key** —
  so a key exfiltrated from inside one container burns one tenant's
  credential, not the node's.

Deferred to a later phase (not governance-critical): the task-marketplace
lifecycle (`/tasks/*` bid/vote/points/veto), points ledger, browser/VNC debug
routes, warm-pool routes (obsolete on CF).

### Plane 2 — Managed runtime (optional)

```
client ←SSE/WS→ Worker ──(authz, then DO id)──→ AgentDO ←WS(outbound)── arx-bridge ←stdio→ engine(claude-code)
                                                  │                          inside Cloudflare Container
                                                  ├─ owns container lifecycle (start/sleepAfter/restart)
                                                  ├─ runtime event log (DO storage, SOT) + outbox → D1
                                                  └─ R2 session snapshots (generation-keyed)
```

- **AgentDO** (extends `Container`): one per agent instance. Persists the
  event log, fans out SSE/WS to clients, schedules alarms (turn watchdog —
  port of the PP-CF `last_progress_at` liveness pattern; outbox drain;
  snapshot cadence).
- **Idle economics — two different WebSockets**: an *idle agent* means the
  **container is asleep** — there is no bridge process and no bridge WS;
  billing stops. The DO treats bridge-WS-absence as the normal idle state
  and lazily starts the container on the next client message. DO WebSocket
  **Hibernation** applies to the *client-side* connections (browser tabs
  left open on a quiet agent) — those cost ~nothing in DO duration.
- **Client-path auth (every hop explicit)**: the Worker validates the
  client JWT and its application/scope claims against D1 **before**
  resolving any DO id. AgentDO ids are derived from
  `(application_id, agent_instance_id)` and the DO re-checks on first
  attach that the presented token's application claim matches its own —
  a routing bug therefore fails closed, never cross-app.
- **Bridge auth**: the DO starts its own container and injects a
  **generation-scoped** per-instance secret as an env var (generation =
  monotonic counter bumped on every container start). The bridge presents
  it in the `bridge-proto/2` **auth frame** (first WS message — never in
  the query string, which gets logged at edges; this resolves former open
  question 2: yes, version the protocol now, while both ends are in
  motion). The **Worker verifies the secret constant-time against the
  expected generation before touching the DO**; a superseded generation's
  WS dials and R2 snapshot writes are rejected — this also kills the
  two-writers race after DO-initiated container replacement. This replaces
  the entire registration-token / TokenReview pod-identity bootstrap dance.

#### Bridge-facing API

The bridge is not WS-only: today it derives an HTTP base from the WS URL and
makes authenticated HTTP calls throughout its life. Every one of these gets
an explicit owner and token lineage in arx-cf:

| Bridge call (today) | arx-cf owner | Auth |
|---|---|---|
| `POST /api/agents/sandbox-bootstrap` (fetch agent JWTs + engine credentials) | **Replaced**: the `bridge-proto/2` auth-frame *response* carries the agent JWT pair + engine credentials (DO pulls them from the governance credentials store at container start) | per-instance secret |
| Token refresh loop (`token.rs`, exit code 10 on failure) | Worker `/auth/refresh` — unchanged semantics | agent refresh JWT |
| `POST /api/conversations/:id/blobs` (content-addressed upload during turns) | Worker route → R2 put + event appended via the AgentDO | agent JWT |
| `GET /bridge/me/tulpa` | Worker route, reads D1 | agent JWT |
| `GET /bridge/me/talents/{name}/archive` | Worker route, streams from R2 | agent JWT |
| `GET /bridge/me/memory/download` | Worker route (see materialization below) | agent JWT |
| `GET /bridge/version` + `/bridge/download` (self-update) | Optional; image rebuild via CI is the primary ship path on CF | agent JWT |

All bridge HTTP goes to the Worker's public URL (same host as the WS dial).
The agent JWT's claims pin `(application_id, agent_instance_id, generation)`,
so the `/bridge/me/*` surface — the agent-identity-scoped routes where a
hole would leak cross-agent data — is checked the same way as the client
path.

#### Memory & file materialization

Rust arx *mounts* scoped memory into the oasis (`~/.<engine>/memory/`);
Containers have no mounts, so the bridge takes over with an explicit
materialize/write-back protocol:

- **Materialize on boot (M2)**: after the auth frame, the bridge downloads
  the agent's readable memory scopes + talent archives via the
  bridge-facing API and lays them out at the same paths the engine expects
  today. Read path is therefore identical from the engine's point of view.
- **Write-back (M3)**: the bridge watches the memory dir and syncs dirty
  files back through the memory API at turn end and at snapshot cadence.
  Conflict rule: server wins on boot, agent-local wins on write-back
  within the agent's *writable* scopes (enforced server-side by scope
  RBAC, not trusted to the bridge); last-writer-wins per key, every write
  audited.
- Talent delivery (M4) rides the same mechanism.

#### Session SOT and snapshots

Container disk is ephemeral and instances can be evicted with no lifetime
guarantee. Engine-internal state and client-visible history have different
owners:

- **Client-visible conversation + runtime event log: SOT = AgentDO
  storage** (projected to D1 via the outbox, per Data placement). Durable
  and queryable regardless of runtime choices.
- **Engine-internal session state: SOT = R2 snapshot, best-effort.** The
  bridge tars the engine session dir **and the agent workspace dir
  (size-bounded; cap TBD at M3, default 512 MB)** to R2: (a) on SIGTERM —
  the 15-minute SIGKILL window is the graceful path; (b) every N minutes
  during active turns; (c) on turn end. Upload goes to a
  **generation-suffixed key and is promoted (pointer update in DO
  storage) only after the upload completes** — a torn upload can never
  destroy the last good snapshot; N generations retained. On cold start
  the bridge restores the promoted snapshot and resumes (`--resume`). If
  restore or resume fails — including torn JSONL from a mid-turn
  snapshot, which is expected and absorbed — the bridge falls back to a
  fresh engine session: the existing `engine_startup_failed` soft-fallback
  path (PR #203) unchanged. The resume/replay prompt states explicitly
  that workspace files beyond the snapshot bound may be missing, so the
  engine re-checks rather than assumes.

Accepted loss mode: hard eviction mid-turn loses engine state since the
last promoted snapshot; the DO transcript is intact, the turn is marked
failed, and the next message starts a fresh engine session with context
replay. Strictly better than today's behavior on an oasis pod kill.

#### Event-log retention (DO 10 GB cap)

The Rust schema hash-partitions conversation/activity tables precisely
because this volume grows unboundedly. Per-agent DOs hit the same wall at
10 GB. M3 ships compaction: segments older than a threshold roll to R2
(JSONL, content-addressed), DO storage keeps the segment index + hot tail.
The same policy bounds the D1 audit projection (cold audit rows roll to R2,
D1 keeps a configurable hot window).

#### Abuse & rate limiting

The WS endpoint and `/auth/*` are public:

- Bridge WS: Worker-side constant-time secret check (above) before any DO
  wake — failed dials never bill DO requests or wake hibernating objects.
- Agent-instance ids are ULIDs (unguessable); enumeration 404s without
  D1-confirmable auth.
- Cloudflare WAF rate-limit rules on `/auth/*` (brute force) and the WS
  upgrade path as defense in depth; per-application request quotas
  enforced in the Worker from the D1 quotas table.

### What the platform deletes outright

Redis presence TTL keys + cross-replica claim (PR #211), orphan sweeper,
warm pool v2 (schema + refill loop), port allocator, k8s/cube providers,
tenant provisioner namespaces, NLB egress allow-lists, template-rebake
pipeline. Estimated: well over a third of today's Rust surface either
disappears or shrinks to a config block. Net-new TS estimate: 15–20K lines;
1.5–2 person-months given PP-CF experience.

## Platform constraints & cost model

> All numbers verified against developers.cloudflare.com on 2026-06-10;
> full fact sheet with sources in `platform-facts.md` in this directory.
> Containers went GA 2026-04-13 — beta-era third-party numbers are stale.

### Constraints that shape the design

- **Disk is ephemeral, period** — fresh disk on every wake and on
  eviction; no instance-lifetime guarantee. This makes the R2 session
  snapshot mandatory, not optional. Mitigant: shutdown delivers SIGTERM
  with SIGKILL only after **15 minutes** — a generous graceful-snapshot
  window the bridge hooks.
- **linux/amd64 only** — matches the planned bridge build target.
- **Bridge transport**: container outbound internet is on by default, so
  the bridge dials the Worker's public `wss://` URL (forwarded to the
  AgentDO). The newer container→Worker hostname-binding path is HTTP-only
  (WS upgrade unverified) — not used.
- **Instance ceiling standard-4 (4 vCPU / 12 GiB / 20 GB)** → API-backed
  engines only. Local-model / GPU engines remain Rust-arx-node territory,
  selected at the protocol layer.
- **Cold start ~1–3 s** (image-size dependent) + engine boot + R2 restore
  → first-message-on-cold-agent budget ~3–6 s **assuming the snapshot
  stays within its size bound** (the bound exists precisely so restore
  doesn't dominate this budget).
- **Account concurrency: 1,500 vCPU / 6 TiB memory.** On `standard-2`
  (1 vCPU / 6 GiB — the default agent size) the binding cap is ~1,000
  concurrently *awake* agents per account; sleeping agents are free and
  uncounted. Ample for v1; raisable via support (M2 gate satisfied).
- **D1: 10 GB/DB, read replication still beta** (single-region writes).
  Governance metadata fits; far-region write latency must be measured at
  M1 (it is one of M1's pass/fail criteria, not an open-ended question).
- **Workers SSE has no wall-clock limit**; client reconnect logic is still
  mandatory (isolate eviction on deploy drops streams).

### Cost model

GA pricing bills vCPU on **active CPU usage only**; memory + disk are
provisioned-while-awake; everything stops when the container sleeps.

| Scenario | Assumptions | Est. monthly |
|---|---|---|
| A. Governance-plane-only node (e.g. PP-CF as federated consumer) | Workers Paid; D1/DO/R2 within included tiers | **≈ $5** |
| B. Node with 20 managed tulpas | `standard-2`, awake 2 h/day each, ~20% active CPU while awake | memory $3.24 + disk $0.18 + vCPU $0.86 ≈ **$4.3/agent → ≈ $90 total** |
| C. Always-awake agent (sleepAfter never fires) | `standard-2`, 24×7, ~10% active CPU | ≈ **$47/agent** |

Per-agent arithmetic (B): memory 6 GiB × 7,200 s × 30 d × $0.0000025 =
$3.24; disk 12 GB × 216k s × $0.00000007 = $0.18; vCPU 0.2 × 216k s ×
$0.00002 = $0.86. Container costs dominate but are not the whole bill: DO
requests (incoming WS messages 20:1), non-hibernating DO duration during
active turns, and DO storage-row writes for event persistence add an
estimated single-digit-dollar overlay at scenario-B scale — included in
the ≈$90 read as margin, to be measured at M2.

Read: a governance-only node is ~two orders of magnitude cheaper than the
$300–600/mo fixed EKS baseline; a 20-tulpa managed node is ~3–7× cheaper,
and — unlike the baseline — scales with actual agent activity instead of
being a fixed floor. The crossover where self-managed density (cubesandbox)
wins is confined to fleets of high-duty-cycle, always-awake agents
(scenario C × many) — exactly the workload the protocol routes to Rust-arx
nodes instead.

## Observability, deploy, retention

- **Correlation**: every turn gets a ULID stamped at the Worker edge and
  threaded through DO events, bridge frames (proto/2 carries it), and
  engine activity — one id to grep a distributed turn end-to-end. Workers
  Logs + tail consumers for streaming debug; Analytics Engine counters for
  turn latency/failure rates and per-app quota burn.
- **Deploy/rollback**: wrangler versioned deploys with gradual rollout;
  **DO class migrations follow the platform's rename/delete rules**
  (irreversible — every class change is reviewed against them); D1
  migrations via wrangler's migration tooling on top of the fresh
  baseline; D1 Time Travel as the backup/restore story for governance
  data. Long-lived SSE streams drop on isolate replacement at deploy —
  client auto-reconnect is part of the SDK contract from M1.
- **Retention**: DO event logs and the D1 audit projection both roll cold
  segments to R2 (see Event-log retention). R2 is the only unbounded
  store, and it's the cheapest.

## Repo & delivery strategy

- **New repo `Alai-sudo/arx-cf`** (TS, Workers + wrangler). Not a directory
  in the arx repo — different toolchain, different deploy lifecycle, sibling
  node implementation. Created after this design is approved.
- This design doc lives in the arx repo (the decision context — what arx-cf
  does and does not inherit — belongs next to the code it forks from).
- arx repo changes in later phases are limited to: bridge `bridge-proto/2`
  + dial-target/auth configurability (small PR to `arx-bridge`), and any
  HAN protocol interface extraction shared by both nodes.

## Milestones

- **M0 — scaffold**: repo, wrangler, CI, D1 schema port (auth, applications,
  scopes, memory, tulpas, talents, audit, credentials — the 31 Postgres
  migrations collapsed into a fresh baseline; pre-1.0, no transitional
  migrations). Baseline rules fixed here: epoch-ms timestamps; partitioned
  conversation tables explicitly NOT ported (runtime data lives in DOs);
  credentials envelope-key scheme (per-app keys wrapped by Workers-Secrets
  master key). JWKS auth middleware, `/health`.
- **M1 — governance plane v1 + first federated consumer**: the API domains
  above, then **PP-CF integrates identity + scoped memory** (runtime stays
  PP-owned). Falsifiable pass/fail, committed before integration starts:
  (1) PP-CF deletes its own user-identity and memory-persistence code
  paths (net-negative diff in PP-CF); (2) auth + memory round-trip p95
  from PP-CF's deployed regions < 150 ms (this measures the D1
  single-region write question and forces its decision); (3) integration
  effort ≤ 5 dev-days. Any criterion failing → stop and re-evaluate the
  two-plane thesis before building Plane 2.
- **M2 — runtime plane MVP**: container image (claude-code + bridge amd64),
  `bridge-proto/2` handshake (auth frame, generation-scoped secret, JWT
  delivery), memory materialize-on-boot, single-agent chat e2e. **Gate
  includes a sleep→wake→second-message cycle** with the documented
  pre-durability expectation asserted (fresh session + context replay) —
  so M3 has a falsifiable before/after, and a green M2 cannot mask the
  every-idle-gap session loss.
- **M3 — durability**: R2 generation-keyed snapshot/restore (+ workspace,
  size-bounded), eviction/resume drill (kill mid-turn, assert loss mode),
  memory write-back sync, event-log compaction to R2, turn watchdog,
  quotas enforcement on container-seconds.
- **M4 — distribution**: `.tulpa` bundle import/export, talent delivery
  into the sandbox, node bootstrap docs ("a HAN node in one deploy").

## Scope

**In (this iteration)**: this design document, the platform fact sheet,
review, and the two spike validations listed in the test plan. No
production code.

**Out**: implementation (M0+ follow after approval, each its own iteration
in `arx-cf`); task-marketplace port; multi-node HAN federation protocol
work; any change to PP-EKS or Rust-arx prod.

## Test plan (for this design)

1. **Spike A — outbound WS from container to DO**: minimal container that
   dials `wss://` back to its own DO and echoes; proves the bridge transport
   path end-to-end (auth env-var injection + generation check included).
2. **Spike B — bridge amd64 in container**: build `arx-bridge` for
   linux/amd64, run it inside a Cloudflare Container with a stub engine,
   confirm process supervision + stdio plumbing work unmodified.
3. **Limits check**: account-level container concurrency quota — satisfied
   by fact sheet (1,500 vCPU / 6 TiB ⇒ ~1,000 awake `standard-2` agents).
4. Design review by a context-free sub-agent (SOP step 6) — done, see
   `review.md`; blockers B1–B3 and should-fixes S1–S10 addressed in this
   revision (S3/S6-injection/write-back assigned to M0/M2/M3 as noted).

Implementation milestones each carry their own browser-verified e2e test
plan per the Red Line (M1's is the PP-CF integration with the three
pass/fail criteria; M2's is the single-agent chat flow incl. the
sleep→wake cycle).

## Open questions

1. Tulpa identity across nodes (Rust-arx ↔ arx-cf): same tulpa id namespace
   or node-prefixed? Protocol question — needs a HAN-level answer before M4
   bundle portability.
2. M3 snapshot size bound default (512 MB proposed) and generation
   retention count — tune from M2 telemetry.

(Former open questions resolved: D1 region latency → M1 pass/fail criterion
2; bridge protocol versioning → `bridge-proto/2`, decided; credentials
encryption → per-app envelope keys, decided at M0.)
