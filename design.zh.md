# arx-cf — Cloudflare 上的双平面 HAN 节点

- **状态**：草案 v2（评审意见已吸收；等待设计批准）
- **日期**：2026-06-10（UTC）
- **分支**：`docs/arx-cf-design`（仅本文档；实现代码落在新仓库）
- **评审**：见本目录 review.md（3 个 blocker + 10 个 should-fix，均已在下文解决或归入里程碑）
- **语言说明**：本页为中文评审副本；仓库内正式文档以英文版为准。

## 目标

构建 **arx-cf**：HAN 节点的第二个实现，TypeScript + Cloudflare 技术栈，定位为
**为其管理的应用提供 agent 治理层**。它主动放弃自管 sandbox 运行时
（cubesandbox / PVM micro-VM），换取零运维部署、scale-to-zero 的成本结构，
以及"一条 `wrangler deploy` = 一个 HAN 节点"的分发故事。

现有的 Rust arx（EKS / cubesandbox）**不被替代**。HAN 协议才是抽象层；
arx（Rust，重型自管运行时）与 arx-cf（TS，Cloudflare 托管运行时）是同一协议
的两个兄弟节点实现。这把"应用代码不与特定云厂商耦合"的原则维持在正确的
高度上：协议是厂商中立的，每个节点实现可以是厂商特定的。

### 为什么是双平面

来自我们自己技术栈的实证：PP 最初构建在 arx 上（PP-EKS），随后 PP-CF 迁移
到了应用自有的 agent loop——因为产品需要拥有会话形态、工具设计、typed
signals 和 turn 语义。**agent 是应用功能（feature）的场景，应用永远想要运行
时所有权**；强加一个运行时中间层只会产生 glue 代码、契约摩擦，最终是出走。
应用真正想从节点获得的是治理：身份、跨应用记忆、授权、审计、配额。

反过来，**用户实体型 agent**（跨应用持续存在的 Tulpa、marketplace 上的
`.tulpa` bundle、没有 agent 基建的第三方轻应用）需要托管运行时——它们不可能
住在任何单个应用里。

因此 arx-cf 有**绑定强度不同的两个平面**：

1. **治理面（HAN 成员资格的必选项）**——身份、tulpa 注册、scoped memory、
   RBAC、审计、配额。纯 API。轻、薄、稳定。应用接入它不丧失任何产品控制权。
2. **运行时面（可选托管服务）**——Cloudflare Containers 上的
   agent-in-sandbox，容器内保留现有 Rust `arx-bridge`。服务于用户实体型
   tulpa 和不想自建 agent 基建的应用。它是*节点出售的一项服务*，不是
   *应用与其 agent 之间的收费站*。

## 架构

### 组件映射

| arx（Rust，现状） | arx-cf | 说明 |
|---|---|---|
| `arx-web`（Axum HTTP/SSE/WS，1.25 万行） | Workers（Hono）+ 每 agent 一个 Durable Object | IO 密集编排；边缘延迟更优 |
| Aurora Postgres（31 个 migration） | 治理元数据用 **D1**（SQLite）；运行时事件日志用 **DO storage**（见数据放置） | 选 D1 而非 Hyperdrive→Aurora：对治理元数据而言，节点自包含比 Postgres 语义更重要 |
| Valkey/Redis：presence key、跨副本 claim、session registry、streams | **Durable Objects** | 每 agent 的 DO 正是 arx 用 Redis presence + Lua 手搓的那个 actor。跨副本路由问题不复存在：路由 = DO id |
| `arx-oasis`：k8s_provider、cube provider、pool、port_allocator、tenant_provisioner（7.7 千行） | **删除**——由 Cloudflare `Container` 类（DO 的子类）取代 | 每个 agent 的 DO 原生拥有其容器生命周期 |
| Warm pool v2（quota/request 表、refill 循环） | **删除**——scale-to-zero + 平台冷启动 | 冷启动 ≈ 容器启动 + engine 启动 + 快照还原；见性能 |
| Reaper / orphan sweeper / 健康监控循环 | DO alarm + Cron Triggers | 大部分被容器 `sleepAfter` 吸收 |
| `arx-bridge`（Rust，3.6 千行；resume-race 修复、自更新） | **Rust crate 保留**，amd64 构建进容器镜像。变更：WS 拨号目标 + 认证握手（`bridge-proto/2`）、HTTP 回调基址改指 Worker（见 bridge 侧 API） | bridge 逻辑（进程监督、resume 兜底、blob 上传、token 刷新）原样移植；变的是传输端点和 token 谱系 |
| Engine（claude-code CLI）在 oasis 内 | 相同，在容器内（**agent-in-sandbox**） | 忠于 Tulpa+Engine-in-Oasis 概念模型；PP-CF 切换前的坑（root flag、settings.json 预烘焙、token 转发）有完整记录可复用 |
| EFS/S3 挂载文件面（scoped memory、talents、workspace） | **R2 + bridge 物化协议**（见记忆与文件物化） | 容器没有挂载机制；文件由 bridge 开机物化、回写同步 |
| ALB/NLB + EKS ingress | Workers 路由 | — |

### 数据放置（每份数据只有一个写者）

- **D1（治理 SOT）**：users、auth、applications、scopes、scope_members、
  tulpas（+versions）、talents 元数据、credentials（加密）、quotas、
  **治理审计**（API 发起的动作：认证事件、scope 变更、应用管理——由执行
  该动作的 Worker 同步写入）。
- **AgentDO storage（运行时 SOT）**：每 agent 的会话 transcript、
  activity/事件日志、turn 状态、快照代数指针。Rust schema 里哈希分区的
  会话表（migration 010/012）**不移植到 D1**——分区本来就是为了吸收这类
  体量，如今它按 agent 分散在各 DO 里。
- **DO → D1 投影（outbox）**：每个 AgentDO 维护一个 outbox 游标；DO alarm
  把治理查询需要的运行时事件（turn 摘要、审计相关的 agent 动作）幂等地
  灌入 D1（事件 ULID 作主键，INSERT OR IGNORE）。因此 `/audit/*` 对运行时
  事件是最终一致的投影，有明文的陈旧度上界（目标 < 60 秒）；DO 事件日志
  是权威。
- **R2**：会话快照（按代数键控）、memory blobs、talent 归档、事件日志冷段
  （见保留策略）。
- **时间戳**：全系统唯一规范表示——**INTEGER 毫秒 epoch，UTC**（SQLite 没有
  时区感知类型；migration 032 的存在就是因为 naive timestamp 坑过我们一次）。

### 平面 1 — 治理（必选）

从现 `arx-web` 表面移植的 API 域，TS/Hono on Workers：

- **身份与认证**：`/auth/*`（register、login、refresh、app-token、
  oauth-login、JWKS 于 `/.well-known/jwks.json`）、`/tokens/issue-for-user`。
  JWT 方案不变，现有 SDK 消费者（PP `arx-client`）可平移。
- **Applications**：`/applications/*` 含配额、审计、启停、密钥轮换、
  应用-用户授权。
- **Scopes RBAC**（migration `030–033` schema）：`scopes`（经 `parent_id`
  的 org/workspace 树）、`scope_members`（多态 `member_type` user|agent）、
  `/scopes` 管理 API、typed extractors → TS 中间件等价物。
- **Memory**：global / tulpa / task / task-group 各级记忆路由、scoped-memory
  强制、`/memory/search`、`/memory/promote`、memory blobs（R2 承载）。
- **Tulpa 注册**：`/tulpas` CRUD、versions/resolve、status/heartbeat、
  bundle 导入/导出/校验（`.tulpa` 单文件 bundle——此前搁置的 bundle 设计
  在这里自然落地）。
- **Talents**：`/talents` CRUD + 归档（R2 承载）。
- **审计**：`/audit/*`——治理审计直接读 D1；运行时事件审计走 DO outbox
  投影（陈旧度上界如上）。
- **Credentials**：`/credentials/*`（engine API key 等）。**静态加密方案
  在 M0 定死**（不是开放问题）：每应用信封密钥，由存于 Workers Secrets 的
  节点主密钥包裹；D1 只存密文。Engine key **按 tulpa 或按应用——绝不用
  节点级共享 key**——从某个容器内被外泄的 key 只烧掉一个租户的凭证，
  不烧掉整个节点。

延后到后续阶段（非治理关键）：任务市场生命周期（`/tasks/*`
bid/vote/points/veto）、积分账本、浏览器/VNC 调试路由、warm-pool 路由
（CF 上已无意义）。

### 平面 2 — 托管运行时（可选）

```
client ←SSE/WS→ Worker ──(鉴权后解析 DO id)──→ AgentDO ←WS(出站)── arx-bridge ←stdio→ engine(claude-code)
                                                 │                        位于 Cloudflare Container 内
                                                 ├─ 拥有容器生命周期（启动/sleepAfter/重启）
                                                 ├─ 运行时事件日志（DO storage，SOT）+ outbox → D1
                                                 └─ R2 会话快照（按代数键控）
```

- **AgentDO**（继承 `Container`）：每 agent 实例一个。持久化事件日志、向
  客户端扇出 SSE/WS、调度 alarm（turn watchdog——移植 PP-CF 的
  `last_progress_at` 活性模式；outbox 排空；快照节拍）。
- **空闲经济学——两条不同的 WebSocket**：*空闲 agent* 意味着**容器在
  休眠**——没有 bridge 进程也没有 bridge WS；计费停止。DO 把
  bridge-WS-不在场当作正常空闲态，在下一条客户端消息到来时惰性拉起容器。
  DO 的 WebSocket **Hibernation** 作用于*客户端侧*连接（挂在安静 agent 上
  的浏览器标签页）——这些连接的 DO 时长费近乎为零。
- **客户端路径鉴权（每一跳显式）**：Worker 在解析任何 DO id **之前**先对
  D1 校验客户端 JWT 及其 application/scope claim。AgentDO 的 id 由
  `(application_id, agent_instance_id)` 派生，DO 在首次 attach 时复核所
  持 token 的 application claim 与自身一致——路由 bug 因此 fail-closed，
  永不跨应用。
- **Bridge 认证**：DO 启动自己的容器时注入一个**按代数（generation）限定**
  的实例密钥环境变量（generation = 每次容器启动递增的单调计数器）。bridge
  在 `bridge-proto/2` 的**认证帧**（首条 WS 消息——绝不放 query string，
  那会被边缘日志记录；这同时解决了原开放问题 2：是的，趁两端都在动，现在
  就给协议定版）中出示该密钥。**Worker 以恒定时间对照预期 generation 校验
  密钥，之后才触碰 DO**；被淘汰 generation 的 WS 拨号和 R2 快照写入一律
  拒绝——这也顺带消灭了 DO 替换容器后的双写者竞态。这套机制取代了原先
  整个 registration-token / TokenReview pod 身份引导流程。

#### Bridge 侧 API

bridge 不是只有 WS：今天它从 WS URL 推导出 HTTP 基址，整个生命周期都在发
认证 HTTP 调用。在 arx-cf 里每一条都有明确归属和 token 谱系：

| bridge 调用（现状） | arx-cf 归属 | 认证 |
|---|---|---|
| `POST /api/agents/sandbox-bootstrap`（取 agent JWT + engine 凭证） | **取代**：`bridge-proto/2` 认证帧的*响应*携带 agent JWT 对 + engine 凭证（DO 在容器启动时从治理面凭证库取出） | 实例密钥 |
| token 刷新循环（`token.rs`，失败则以 code 10 退出） | Worker `/auth/refresh`——语义不变 | agent refresh JWT |
| `POST /api/conversations/:id/blobs`（turn 中内容寻址上传） | Worker 路由 → R2 写入 + 经 AgentDO 追加事件 | agent JWT |
| `GET /bridge/me/tulpa` | Worker 路由，读 D1 | agent JWT |
| `GET /bridge/me/talents/{name}/archive` | Worker 路由，从 R2 流式下发 | agent JWT |
| `GET /bridge/me/memory/download` | Worker 路由（见下文物化） | agent JWT |
| `GET /bridge/version` + `/bridge/download`（自更新） | 可选；CF 上镜像经 CI 重建是主要发布路径 | agent JWT |

bridge 的所有 HTTP 都打到 Worker 的公网 URL（与 WS 拨号同主机）。agent JWT
的 claim 锁定 `(application_id, agent_instance_id, generation)`，于是
`/bridge/me/*` 这块 agent 身份限定面——一旦有洞就会跨 agent 泄数据的那块——
与客户端路径用同一套校验。

#### 记忆与文件物化

Rust arx 把 scoped memory **挂载**进 oasis（`~/.<engine>/memory/`）；
容器没有挂载，由 bridge 用显式的物化/回写协议接管：

- **开机物化（M2）**：认证帧之后，bridge 经 bridge 侧 API 下载该 agent 可读
  的 memory scope + talent 归档，按 engine 今天期望的相同路径铺好。读路径
  对 engine 完全透明。
- **回写（M3）**：bridge 监视 memory 目录，在 turn 结束和快照节拍把脏文件
  经 memory API 同步回去。冲突规则：开机时服务端赢；回写时 agent 本地在其
  *可写* scope 内赢（由服务端 scope RBAC 强制，不信任 bridge）；按 key
  last-writer-wins，每次写入都进审计。
- Talent 下发（M4）复用同一机制。

#### 会话 SOT 与快照

容器磁盘是 ephemeral 的，实例可能被驱逐且无生命周期保证。engine 内部状态
与客户端可见历史的所有者不同：

- **客户端可见会话 + 运行时事件日志：SOT = AgentDO storage**（经 outbox
  投影到 D1，见数据放置）。无论运行时怎么选，这部分都持久、可查询。
- **engine 内部会话状态：SOT = R2 快照，尽力而为。** bridge 把 engine 会话
  目录**连同 agent workspace 目录（限定大小；上限 M3 定，默认 512 MB）**
  打 tar 上传 R2：(a) 收到 SIGTERM 时——15 分钟 SIGKILL 宽限窗就是优雅
  路径；(b) 活跃 turn 期间每 N 分钟；(c) turn 结束时。上传写入**带代数后缀
  的 key，只有上传完成后才晋升（更新 DO storage 里的指针）**——残缺上传
  永远不可能毁掉最后一个完好快照；保留 N 代。冷启动时 bridge 还原已晋升
  的快照并恢复（`--resume`）。若还原或 resume 失败——包括 turn 中途快照
  产生的残缺 JSONL，这是预期内且被吸收的——bridge 退回全新 engine 会话：
  即现有的 `engine_startup_failed` 软兜底路径（PR #203），原样不动。
  resume/重放提示词中明确声明超出快照上限的 workspace 文件可能缺失，
  让 engine 去复核而不是假设存在。

接受的丢失模式：turn 中途硬驱逐丢掉自最后一次晋升快照以来的 engine 状态；
DO transcript 完好，该 turn 标记失败，下一条消息以上下文重放开启全新
engine 会话。严格优于今天 oasis pod 被杀时的行为。

#### 事件日志保留（DO 10 GB 上限）

Rust schema 对会话/activity 表做哈希分区，正是因为这类体量无界增长。
每 agent 的 DO 在 10 GB 撞上同一堵墙。M3 交付压实（compaction）：超过阈值
的旧段滚动到 R2（JSONL，内容寻址），DO storage 保留段索引 + 热尾。同一策略
也约束 D1 审计投影（冷审计行滚到 R2，D1 保留可配置的热窗口）。

#### 滥用与限流

WS 端点和 `/auth/*` 是公网的：

- bridge WS：Worker 侧恒定时间密钥校验（见上）在任何 DO 唤醒之前——失败
  的拨号永远不产生 DO 请求计费、也不唤醒休眠对象。
- agent 实例 id 用 ULID（不可猜测）；无法经 D1 确认的探测一律 404。
- Cloudflare WAF 限流规则覆盖 `/auth/*`（暴力破解）和 WS 升级路径作为纵深
  防御；按应用的请求配额由 Worker 从 D1 quotas 表强制执行。

### 平台直接删掉的东西

Redis presence TTL key + 跨副本 claim（PR #211）、orphan sweeper、warm
pool v2（schema + refill 循环）、端口分配器、k8s/cube provider、租户
provisioner 命名空间、NLB 出口白名单、模板 rebake 流水线。估算：今天
Rust 表面的三分之一以上要么消失、要么缩成一个配置块。净新增 TS 估
1.5–2 万行；以 PP-CF 经验打底约 1.5–2 人月。

## 平台约束与成本模型

> 所有数字于 2026-06-10 对照 developers.cloudflare.com 逐条核实；
> 含来源的完整事实表见本目录 platform-facts.md。
> Containers 已于 2026-04-13 GA——beta 时期的第三方数字已过期。

### 塑造设计的约束

- **磁盘就是 ephemeral，没有例外**——每次唤醒和驱逐都是全新磁盘；无实例
  生命周期保证。这使 R2 会话快照成为必需品而非可选项。缓解：关停先发
  SIGTERM，**15 分钟**后才 SIGKILL——bridge 钩住这个宽裕的优雅快照窗口。
- **仅 linux/amd64**——与计划的 bridge 构建目标一致。
- **bridge 传输**：容器出站互联网默认开启，bridge 拨 Worker 的公网
  `wss://` URL（转发到 AgentDO）。较新的容器→Worker hostname-binding 路径
  仅 HTTP（WS 升级未经验证）——不采用。
- **实例上限 standard-4（4 vCPU / 12 GiB / 20 GB）** → 只支持 API 型
  engine。本地模型 / GPU engine 仍是 Rust-arx 节点的领地，在协议层选路。
- **冷启动 ~1–3 秒**（取决于镜像大小）+ engine 启动 + R2 还原 → 冷 agent
  首条消息预算 ~3–6 秒，**前提是快照不超其大小上限**（上限的存在就是为了
  让还原不吞掉这个预算）。
- **账户并发：1,500 vCPU / 6 TiB 内存。** 以 `standard-2`（1 vCPU /
  6 GiB——默认 agent 规格）计，约束项是内存，约 **1,000 个同时醒着的
  agent**/账户；休眠 agent 免费且不计数。v1 充裕；可经 support 提额
  （M2 闸门满足）。
- **D1：10 GB/库，读复制仍是 beta**（单区域写）。治理元数据放得下；
  远区域写延迟必须在 M1 实测（它是 M1 的通过/失败标准之一，不是开放式
  问题）。
- **Workers SSE 无墙钟时限**；客户端重连逻辑仍然必需（部署时 isolate
  替换会掐断长流）。

### 成本模型

GA 定价下 vCPU 按**活跃 CPU 使用**计费；内存 + 磁盘按配置规格、醒着的
墙钟时间计；容器休眠后一切计费停止。

| 场景 | 假设 | 估算月费 |
|---|---|---|
| A. 纯治理面节点（如 PP-CF 作为联邦接入方） | Workers Paid；D1/DO/R2 在免费额度内 | **≈ $5** |
| B. 托管 20 个 tulpa 的节点 | `standard-2`，每天醒 2 小时，醒时 ~20% 活跃 CPU | 内存 $3.24 + 磁盘 $0.18 + vCPU $0.86 ≈ **$4.3/agent → 合计 ≈ $90** |
| C. 常醒 agent（sleepAfter 永不触发） | `standard-2`，24×7，~10% 活跃 CPU | ≈ **$47/agent** |

单 agent 算式（B）：内存 6 GiB × 7,200 s × 30 天 × $0.0000025 = $3.24；
磁盘 12 GB × 21.6 万 s × $0.00000007 = $0.18；vCPU 0.2 × 21.6 万 s ×
$0.00002 = $0.86。容器是大头但不是全部：DO 请求（入站 WS 消息按 20:1
计）、活跃 turn 期间非休眠的 DO 时长、事件持久化的 storage 行写入，在
场景 B 规模下估算为个位数美元的附加项——已含在 ≈$90 的余量里，M2 实测。

解读：纯治理节点比 $300–600/月的固定 EKS 基线便宜约两个数量级；20-tulpa
托管节点便宜约 3–7 倍，且——与固定底座不同——随真实 agent 活跃度伸缩。
自管密度（cubesandbox）反超的交叉点被限定在高占空比、常醒的 agent 舰队
（场景 C × 多个）——恰好是协议层会路由给 Rust-arx 节点的负载。

## 可观测性、部署、保留

- **关联**：每个 turn 在 Worker 边缘盖一个 ULID，贯穿 DO 事件、bridge 帧
  （proto/2 携带）、engine activity——一个 id 即可 grep 一次分布式 turn 的
  全链路。Workers Logs + tail consumer 做流式调试；Analytics Engine 计数器
  记录 turn 延迟/失败率与按应用配额消耗。
- **部署/回滚**：wrangler 版本化部署 + 灰度放量；**DO class 迁移遵循平台
  的 rename/delete 规则**（不可逆——每次 class 变更都对照评审）；D1 在
  基线之上用 wrangler 迁移工具；D1 Time Travel 作为治理数据的备份/恢复
  方案。部署时 isolate 替换会掐断长 SSE 流——客户端自动重连从 M1 起就是
  SDK 契约的一部分。
- **保留**：DO 事件日志与 D1 审计投影都把冷段滚到 R2（见事件日志保留）。
  R2 是唯一无界的存储，也是最便宜的。

## 仓库与交付策略

- **新仓库 `Alai-sudo/arx-cf`**（TS，Workers + wrangler）。不放在 arx 仓库
  的子目录里——工具链不同、部署生命周期不同、是兄弟节点实现。设计批准后
  创建。
- 本设计文档存于 arx 仓库（决策上下文——arx-cf 继承与不继承什么——应当
  紧挨着它所分叉的代码）。
- 后续阶段对 arx 仓库的改动仅限于：bridge 的 `bridge-proto/2` + 拨号目标/
  认证可配置化（对 `arx-bridge` 的小 PR），以及两个节点共享的 HAN 协议
  接口抽取。

## 里程碑

- **M0 — 脚手架**：仓库、wrangler、CI、D1 schema 移植（auth、applications、
  scopes、memory、tulpas、talents、audit、credentials——31 个 Postgres
  migration 坍缩为全新基线；pre-1.0，不留过渡 migration）。基线规则在此
  定死：毫秒 epoch 时间戳；分区会话表明确**不**移植（运行时数据住 DO）；
  凭证信封密钥方案（每应用密钥由 Workers Secrets 主密钥包裹）。JWKS 认证
  中间件、`/health`。
- **M1 — 治理面 v1 + 第一个联邦接入方**：上述 API 域，然后 **PP-CF 接入
  身份 + scoped memory**（运行时仍归 PP 自有）。可证伪的通过/失败标准，
  接入开始前即承诺：(1) PP-CF 删除自己的用户身份与记忆持久化代码路径
  （PP-CF 出现净负 diff）；(2) 从 PP-CF 部署区域测 auth + memory 往返
  p95 < 150 ms（这同时实测 D1 单区域写问题并迫使其落定）；(3) 接入工作量
  ≤ 5 人日。任一标准不达 → 停下来，在建平面 2 之前重估双平面论点。
- **M2 — 运行时面 MVP**：容器镜像（claude-code + bridge amd64）、
  `bridge-proto/2` 握手（认证帧、按代数限定的密钥、JWT 下发）、记忆开机
  物化、单 agent 聊天 e2e。**闸门包含一轮 sleep→唤醒→第二条消息**，并断言
  文档化的耐久性前预期（全新会话 + 上下文重放）——这样 M3 有可证伪的
  前后对照，绿色的 M2 也掩盖不了每个空闲间隙丢会话的事实。
- **M3 — 耐久性**：R2 按代数键控的快照/还原（含 workspace，限定大小）、
  驱逐/恢复演练（turn 中途 kill，断言丢失模式）、记忆回写同步、事件日志
  压实到 R2、turn watchdog、按容器秒的配额强制。
- **M4 — 分发**：`.tulpa` bundle 导入/导出、talent 下发进 sandbox、节点
  引导文档（"一次部署一个 HAN 节点"）。

## 范围

**本迭代之内**：本设计文档、平台事实表、评审，及测试计划所列两个 spike
验证。不含生产代码。

**之外**：实现（M0+ 在批准后启动，各自在 `arx-cf` 里走独立迭代）；任务
市场移植；多节点 HAN 联邦协议工作；对 PP-EKS 或 Rust-arx 生产的任何改动。

## 测试计划（针对本设计）

1. **Spike A — 容器到 DO 的出站 WS**：最小容器拨 `wss://` 回自己的 DO 并
   回显；端到端验证 bridge 传输路径（含认证环境变量注入 + generation
   校验）。
2. **Spike B — bridge amd64 进容器**：为 linux/amd64 构建 `arx-bridge`，
   在 Cloudflare Container 内带 stub engine 运行，确认进程监督 + stdio
   管道原样可用。
3. **额度核查**：账户级容器并发配额——事实表已满足（1,500 vCPU / 6 TiB ⇒
   约 1,000 个醒着的 `standard-2` agent）。
4. 无上下文子 agent 的设计评审（SOP 第 6 步）——已完成，见 review.md；
   blocker B1–B3 与 should-fix S1–S10 已在本修订中解决（S3/S6 注入/回写
   按注分别归入 M0/M2/M3）。

各实现里程碑自带浏览器验证的 e2e 测试计划（红线要求）：M1 是带三条通过/
失败标准的 PP-CF 接入；M2 是含 sleep→唤醒循环的单 agent 聊天流。

## 开放问题

1. 跨节点（Rust-arx ↔ arx-cf）的 tulpa 身份：同一 tulpa id 命名空间还是
   按节点加前缀？协议层问题——M4 bundle 可携带性之前需要 HAN 层面的答案。
2. M3 快照大小上限默认值（拟 512 MB）与代数保留数——由 M2 遥测调参。

（已关闭的原开放问题：D1 区域延迟 → M1 通过/失败标准 2；bridge 协议定版 →
`bridge-proto/2`，已决；凭证加密 → 每应用信封密钥，M0 定死。）
