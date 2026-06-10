# Cloudflare Platform Fact Sheet

Verified live against developers.cloudflare.com on **2026-06-10**.
Cloudflare Containers + Sandbox SDK went **GA on 2026-04-13**; most
third-party blog posts predate GA and quote stale beta limits/pricing.

## Containers

Workers Paid plan required; no free tier.

### Instance types

| Type | vCPU | Memory | Disk |
|---|---|---|---|
| lite | 1/16 | 256 MiB | 2 GB |
| basic | 1/4 | 1 GiB | 4 GB |
| standard-1 | 1/2 | 4 GiB | 8 GB |
| standard-2 | 1 | 6 GiB | 12 GB |
| standard-3 | 2 | 8 GiB | 16 GB |
| standard-4 | 4 | 12 GiB | 20 GB |

Larger sizes only via Cloudflare support (custom configurations).

### Pricing

- vCPU: **$0.000020 / vCPU-s, billed on ACTIVE CPU usage only** (GA
  active-CPU pricing; pre-GA allocated-vCPU billing is obsolete).
  375 vCPU-min/mo included.
- Memory: **$0.0000025 / GiB-s**, provisioned, wall-clock while running.
  25 GiB-hr/mo included.
- Disk: **$0.00000007 / GB-s**, provisioned, wall-clock. 200 GB-hr/mo incl.
- **Billing stops entirely while asleep** (scale to zero).
- Egress: NA/EU $0.025/GB (1 TB/mo incl.); Oceania/KR/TW $0.05/GB
  (500 GB incl.); rest $0.04/GB (500 GB incl.).

### Limits & runtime behavior

- Account concurrency: **1,500 vCPU / 6 TiB memory / 30 TB disk**
  concurrent; 50 GB total image storage. No per-instance-count cap
  documented — resource-bounded. Higher via support.
- Cold start: **~1–3 s**, image-size dependent.
- `sleepAfter` configurable; default shutdown soon after last request.
- **Disk is ephemeral, period.** Fresh disk on every wake; same on
  eviction. Disk snapshots "coming soon".
- **No instance-lifetime guarantee.** Shutdown = SIGTERM, then SIGKILL
  after **15 minutes** — a generous graceful-snapshot window. Instance may
  be rebooted elsewhere; plan for involuntary restarts with state loss.
- Architecture: **linux/amd64 only**.

### Outbound networking (bridge transport)

- **Internet access is on by default** — a container process can open an
  outbound `wss://` (port 443) to any public hostname, including a
  Worker's public URL that forwards/attaches the WS to a Durable Object.
- Controls: `enableInternet=false`, `allowedHosts` / `deniedHosts`;
  with internet off only ports 80/443 + Cloudflare DNS are reachable;
  programmable `outbound` handlers intercept ports 80/443 only.
- Container→Worker **hostname-binding path (2026-03-26) is HTTP-only**;
  WebSocket upgrade over it is UNVERIFIED — use the public `wss://`
  egress route for the bridge.
- Inbound WS into a container works via the Container class's default
  `fetch` forwarding.

## Durable Objects

- Requests: 1M/mo incl., then $0.15/M. Incoming WS messages billed 20:1.
- Duration: 400k GB-s/mo incl., then $12.50/M GB-s.
- **WebSocket Hibernation: zero duration charges while hibernating with
  open connections**; each WS connection = one billable request. This is
  the economic core of "thousands of idle agents cost ~nothing".
- SQLite-backed DO storage (billing live since Jan 2026): reads 25B/mo
  incl. then $0.001/M rows; writes 50M/mo incl. then $1.00/M rows;
  storage 5 GB-mo incl. then **$0.20/GB-mo**. **Max 10 GB per DO.**
- DO count unlimited; 500 DO classes/account.

## D1

- **Max 10 GB per database**; 50,000 databases/account (Paid).
- Reads 25B/mo incl. then $0.001/M rows; writes 50M/mo incl. then
  $1.00/M rows; storage 5 GB incl. then **$0.75/GB-mo** (note: 3.75×
  DO-SQLite storage price).
- Max query/batch duration 30 s.
- **Read replication: still public beta (since 2025-04), NOT GA.**
  Sessions API via Worker binding only; replicas free, billing unchanged.

## Workers (Paid)

- CPU time 30 s/request default, configurable to **5 min** (idle/IO time
  excluded).
- **No wall-clock limit on streaming HTTP responses (SSE)** while client
  stays connected. Cron/alarm/queue handlers cap at 15 min.
- 128 MB per isolate; max 6 simultaneous outbound connections awaiting
  headers (established streams excluded).
- Practical: isolate eviction on deploy can drop long SSE streams —
  client reconnect logic is mandatory anyway.

## R2

- Storage $0.015/GB-mo (Standard); IA $0.01 + $0.01/GB retrieval.
- Class A $4.50/M, Class B $0.36/M. **Egress free.**
- Free tier: 10 GB-mo, 1M Class A, 10M Class B.

## Unverified / not documented

- Per-plan tiering of container concurrency limits (one published set;
  more via support only).
- WS upgrade over container→Worker hostname binding (HTTP-only per
  changelog).
- arm64 container support (docs: build amd64; no arm64 statement).
- Explicit max-instance count (only vCPU/memory/disk caps).

## Sources

Containers [pricing](https://developers.cloudflare.com/containers/pricing/)
· [limits](https://developers.cloudflare.com/containers/platform-details/limits/)
· [FAQ](https://developers.cloudflare.com/containers/faq/)
· [outbound traffic](https://developers.cloudflare.com/containers/platform-details/outbound-traffic/)
· [GA changelog 2026-04-13](https://developers.cloudflare.com/changelog/post/2026-04-13-containers-sandbox-ga/)
· [outbound Workers changelog 2026-03-26](https://developers.cloudflare.com/changelog/post/2026-03-26-outbound-workers/)
· DO [pricing](https://developers.cloudflare.com/durable-objects/platform/pricing/)
· [limits](https://developers.cloudflare.com/durable-objects/platform/limits/)
· D1 [pricing](https://developers.cloudflare.com/d1/platform/pricing/)
· [limits](https://developers.cloudflare.com/d1/platform/limits/)
· [read replication](https://developers.cloudflare.com/d1/best-practices/read-replication/)
· Workers [limits](https://developers.cloudflare.com/workers/platform/limits/)
· R2 [pricing](https://developers.cloudflare.com/r2/pricing/)
· [WS-to-container example](https://developers.cloudflare.com/containers/examples/websocket/)
