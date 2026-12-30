# Cloudflare 成本优化计划

- 状态：Proposed（研究与实施计划；尚未批准任何生产变更）
- 日期：2026-12-30
- 目标仓库：`cjy0812/gkd-subscription-hub`
- 规划基线：`main` @ `3799b63b0cde18773026cbc88adb2881f0a40ec7`
- 计划分支：`docs/cloudflare-cost-optimization`
- 实施负责人：待维护者指定
- 范围：Cloudflare Workers、Static Assets、Workers Observability、KV、D1、R2 与订阅 HTTP 分发链路

> 本文只建立研究、实验和验收路线，不表示这些优化已实施或已获生产变更批准。任何代码、Worker 配置、缓存规则、计费套餐、资源权限、Bucket 访问策略或生产部署变更，都必须在对应实施任务中单独审查并取得明确授权。

## 1. Summary

优先验证 **Static Assets 是否可以在不执行 Worker 的情况下直接交付**。当前 Wrangler 配置将 `assets.run_worker_first` 设为 `true`，Cloudflare 文档明确说明这会无条件先调用 Worker；而未调用 Worker 的静态资源请求可免费且不限量。相比单纯扩大缓存 TTL，这条路径有机会减少计费 Worker 请求本身。

其次测量并优化 Observability 数据量、订阅响应缓存、历史版本读取与 KV/D1/R2 热路径。所有建议必须使用同一请求负载和可对照的 Cloudflare 指标验证；没有基线前不估算节省百分比或金额。

### 优先级

| 优先级 | 方向                            | 当前判断                                       | 主要收益假设                                             |
| ------ | ------------------------------- | ---------------------------------------------- | -------------------------------------------------------- |
| P0     | Static Assets Worker-first 路由 | 源码与官方行为已确认；流量构成未测             | 让静态资源绕过 Worker，减少 Worker invocation            |
| P1     | Observability 采样与脱敏        | 当前配置和账户状态已读取；日用量未取得         | 避免 Free 日限额造成日志/Trace 停采，降低遥测数据量      |
| P1     | HTTP 缓存与条件请求             | 已确认部分响应头和 Cache API；边缘命中率未证实 | 减少 Worker CPU、上游读取、R2 GET 与解压                 |
| P2     | KV / D1 / R2 读取热路径         | 已定位部分读路径；使用量未测                   | 减少重复 KV/D1 读、R2 操作和无效扫描                     |
| P3     | R2 统一分块存储 PoC             | 已有 ADR；实现与 ROI 尚未完成                  | 复用跨版本重复块，降低物理存储，但可能增加请求和计算成本 |
| P3     | 其他实验性能力                  | 未证实存在正 ROI                               | 仅在指标指出瓶颈后研究                                   |

## 2. Goals / Non-Goals

### Goals

- 降低每 1,000 次有效订阅请求的 Worker invocation、CPU、KV/D1/R2 操作与可计费遥测量。
- 在相同请求负载下比较优化前后的总成本、错误率、延迟和数据新鲜度。
- 优先利用当前 Workers、Static Assets、KV、D1、R2 和缓存能力，不为未经验证的收益增加付费服务或新依赖。
- 保持公开订阅 URL、原始文件字节、历史版本语义、管理认证和数据完整性。
- 所有优化有明确验证门槛和可回滚路径。

### Non-Goals

- 不为节省成本而关闭必要的错误诊断、认证、安全检查或历史完整性校验。
- 不修改上游 GKD 仓库，不改变 Provider 支持范围，不改变既有订阅协议。
- 不把 R2 历史归档 Bucket 改为公开访问，不通过公开 R2 URL 绕过 Worker 的历史版本校验与访问策略。
- 不在本计划中直接确定 R2 分块算法、块大小、压缩算法、Manifest/D1 Schema、GC 或旧对象迁移方案。
- 不因为单项指标变低就认定总成本下降；必须同时检查请求费、CPU、KV、D1、R2、Observability 和维护成本。
- 不以升级 Workers 付费套餐、启用新付费产品作为默认优化方案。

## 3. Baseline：已确认事实与未证实事项

审计时间：2026-12-30。仓库事实来自规划基线的源码、配置、测试和工程文档；Cloudflare 运行状态来自账户只读 API。未取得的指标均保持待验证。

### 3.1 仓库和运行架构

| 项目           | 已确认事实                                                                                                                 | 证据位置                                                                                   |
| -------------- | -------------------------------------------------------------------------------------------------------------------------- | ------------------------------------------------------------------------------------------ |
| Worker 入口    | 单一 Worker 处理门户、管理 API、Webhook、订阅分发及 Cron                                                                   | `src/index.ts`                                                                             |
| 静态资产       | 目录为 `apps/admin/dist`，绑定 `ASSETS`，SPA fallback 开启                                                                 | `wrangler.jsonc`                                                                           |
| Worker-first   | `assets.run_worker_first = true`                                                                                           | `wrangler.jsonc`                                                                           |
| Admin 构建路径 | Vite base 为 `/admin/`；页面路由使用根路径 history                                                                         | `apps/admin/vite.config.ts`、`apps/admin/src/router.ts`                                    |
| Cron           | 每 6 小时运行                                                                                                              | `wrangler.jsonc`、`src/index.ts`                                                           |
| 普通订阅文件   | 每次请求先读取项目索引；上游 Provider fetch 设置 `cacheEverything: true`、`cacheTtl: 60`；对外响应设置约 60 秒缓存头       | `src/routes/subscription.ts`、`src/services/providers.ts`                                  |
| 目录与预览     | 目录页使用 `no-store`；Markdown HTML 预览为 60 秒；预览 SPA 使用 `no-store`                                                | `src/routes/subscription.ts`                                                               |
| 历史版本       | D1 查找版本、R2 存储 Gzip 完整对象、SHA-256 校验；Worker Cache API 是可失败的优化层                                        | `src/routes/subscription.ts`、`src/services/version-history.ts`、`src/storage/versions.ts` |
| 历史预算       | D1 维护归档容量与每日 R2 读写预算；当前迁移默认归档容量为 512 MiB，每日新对象上限 200、R2 GET 预算 20,000、R2 PUT 预算 200 | `migrations/0001_create_subscription_archive.sql`、`src/storage/versions.ts`               |
| R2 访问边界    | 归档 Bucket 保持私有；现有归档读取必须通过 Worker                                                                          | `AGENTS.md`、`docs/engineering/architecture-overview.md`、ADR 0001                         |

### 3.2 Cloudflare 账户只读状态

2026-12-30 通过 Cloudflare API 读取到：

- Worker 使用模型字段为 `standard`。这只是 Worker usage model，不单独证明当前账户实际账单套餐或当月费用。
- Worker Observability、Logs、Traces 均启用；根采样率为 1，Logs 采样率为 1，Traces 采样率为 1，即当前配置为 100% head sampling。
- Logs 与 Traces 的 `persist` 均为 true；Invocation Logs 开启。
- `redact_query_string` 为 false，日志/Trace 中 URL 查询串脱敏当前未启用。
- Logpush 为 false。
- Observability Usage Limit API 返回 plan=free、status=normal、sample_rate=1、daily limit=500,000,000 bytes。该接口返回的是账户级采集限额状态，不等同于实际当天已摄入字节数。

### 3.3 关键未知项

以下都不能凭源码或套餐说明推断为当前实际账单：

- [ ] 最近 7/30 天 Worker 日/月请求数、CPU 用量、超额费用和各路由请求占比。
- [ ] 静态资源请求中，JS/CSS/图片/字体与 HTML 导航各自占比。
- [ ] 当前 Workers Logs / Traces 每小时及每日实际摄入字节、数据存储量和是否接近日限额。
- [ ] KV 读、写、删除、List 的实际数量和免费额度余量。
- [ ] D1 rows read、rows written、数据库存储量及主要高扫描查询。
- [ ] R2 Standard 存储量、Class A / Class B 请求数、缓存命中率和实际计费周期。
- [ ] Workers Cache / Cache API / CDN 实际 HIT、MISS、BYPASS 比例；响应头中的 `s-maxage` 不足以证明 Cloudflare 边缘已经缓存该 Worker 响应。
- [ ] 实际 R2 订阅创建时间与 2027-01-01 起适用的存储单价。
- [ ] 用户端请求分布、缓存冷启动频率、订阅内容更新后可接受的新鲜度 SLA。

## 4. 成本模型与判断原则

所有成本核算先统计用量，再套用对应账号的真实套餐与计费周期。官方标准价是预算参考，不代表本账户当前已经产生了相同费用。

### 4.1 Workers 请求与 CPU

Cloudflare 当前公开的 Workers 价格说明：

- Workers Free：100,000 requests/day；CPU 时间 10 ms/invocation。
- Standard：10 million requests/month included，超出后 $0.30 / million；30 million CPU milliseconds/month included，超出后 $0.02 / million CPU milliseconds。
- Worker 子请求不另计 Workers 入站请求；未触发 Worker 的 Static Assets 请求免费且不限量。
- Workers Cache 命中仍按标准请求费计费；命中可避免 Worker CPU 执行，但不能消除该请求的计费。

因此，P0 的核心指标是 **有多少请求可从 Worker invocation 变为纯 Static Asset 请求**，而不只是缓存命中率。

### 4.2 Observability

Cloudflare Observability 自 2026-12-01 起按摄入量与存储量计费：

- Free：0.5 GB/day 摄入额度、七天保留；达到日限额后停止摄入，UTC 午夜重置。
- Paid：50 GB / billing cycle 摄入额度，超额 $0.25/GB；10 GB-month 存储额度，超额 $0.10/GB-month。

当前账户 API 返回 Free 且 status=normal。当前采样率降到更低值未必减少当前账单，因为 Free 额度以内没有超量费用；它更直接的价值是控制遥测量、降低触达日上限后停采的风险。若实际账单套餐与账户 API 状态不一致，按 Billing 页面/发票核实。

### 4.3 KV / D1 / R2

- KV Free 额度：100,000 keys read/day、1,000 writes/deletes/lists per day；超限后对应类型操作会失败。Paid 超额价格按读、写/删/List 分别计算。
- D1 Free 额度：5 million rows read/day、100,000 rows written/day、5 GB 存储。读取计量基于查询扫描的行数，不只是返回行数。
- R2 Standard Free 额度：10 GB-month、1 million Class A、10 million Class B；Internet egress 免费。超额度后 Standard 存储与 Class A/B 操作分别计价。
- R2 存储价格将在 2027-01-01 调整：新订阅/重新订阅的 PAYG 价格为 $0.0185/GB-month；2027-01-01 前已开始的 PAYG 订阅可维持 $0.015 至 2027-03-15，之后为 $0.0185。当前账户的 R2 订阅起始时间尚未核实。

**重要判断**：R2 出网免费不等于 R2 读取、写入、存储都免费；分块可能减少存储字节，却增加对象数量、Class A/B 操作、D1 读写和 Worker CPU。

## 5. 实施路线

### Phase 0 — 建立可重复的成本基线

**目标**：先知道花费在哪里，防止优化错误瓶颈。

**范围**

- 读取最近 7 天和 30 天的 Worker invocations、CPU、成功/错误和请求分布。
- 分析静态资源请求、Admin 导航、订阅文件、历史版本、公共 API、Webhook、Cron 的占比。
- 读取 Workers Observability 实际摄入字节及日限额使用情况。
- 读取 KV、D1、R2 实际用量及对应计费区间。
- 对已有日志与 Traces 做查询，识别最常触发的路由、较高 CPU 操作、重复 KV/D1 读取及 R2 访问。

**验收**

- [ ] 输出带时间范围、账号/资源、数据单位和查询口径的基线报告。
- [ ] 分开记录免费额度内用量与可能产生费用的超额用量。
- [ ] 能按路由/请求类型归因主要 Worker invocation。
- [ ] 不能分路由或缺失的指标明确标为“不可归因/未取得”，不得估算补齐。

**退出条件**：基线覆盖至少一个完整 7 天观察窗口；短期异常（部署、集中测试、爬虫流量）单独标记。

### Phase 1 — Static Assets 绕过 Worker（P0）

**目标**：在不改变应用语义的前提下，让确定的静态文件请求直接命中 Workers Static Assets。

**当前依据**

- Wrangler 将 `run_worker_first` 设置为 true，当前配置下每个请求都先调用 Worker。
- Admin 的 Vite base 为 `/admin/`；构建产物包含 Vite assets 和 public/provider-logos。
- Worker 仍负责数字订阅路由、API、Webhook、兼容订阅入口和 Admin SPA 路由映射。
- Cloudflare 支持将 `run_worker_first` 配置为 glob pattern 数组；负向规则优先于正向规则。未触发 Worker 且匹配 Static Asset 的请求可免费交付。

**候选 PoC**

优先采用保守实验：保持应用需要的 Worker-first 路由与 404 语义，只对构建产物中已核实的静态文件路径配置负向规则，例如 Vite 生成的 `/admin/assets/*` 和仓库 public 目录中实际存在的 `/admin/provider-logos/*`。这只是候选规则，不是最终配置；必须读取构建产物清单，防止遗漏图标、字体或新增 public 资源。

另行评估更激进的选择性 Worker-first 路由。若通过 SPA fallback 改变了 Worker 不参与时的响应路径，必须单独验证未知 URL、HTML 导航、缺失静态文件、订阅数字路由和 404 语义，不能默认所有未匹配路径都可以返回 SPA index。

**必须验证的请求**

- [ ] `/` 公共门户 HTML。
- [ ] `/admin/`、`/admin/login`、`/admin/dashboard`、`/admin/projects` 等 Admin SPA 路由。
- [ ] Vite JS/CSS chunk、provider logos 及构建产物中的全部其他 public assets。
- [ ] `/admin/api`、`/admin/api/*` 仍进入 Worker 且认证结果不变。
- [ ] `/api/public`、`/api/public/*` 仍进入 Worker。
- [ ] `/hooks/notify` 仍执行鉴权与项目校验。
- [ ] `/gkd.json5` 旧兼容入口行为不变。
- [ ] 数字订阅路径、目录、当前订阅文件和历史版本仍由 Worker 处理。
- [ ] 未知路径与缺失静态文件仍符合现有 404/SPA 约定。
- [ ] Admin 资源 URL、缓存头、Content-Type、CORS 与安全响应头无回归。
- [ ] Preview 与 Production 的资源绑定、访问凭据和数据资源隔离不变。

**成本对照**

- 对同一浏览器操作流量采集优化前后 Worker invocation，重点看 JS/CSS/图片/字体请求是否从 Worker invocation 转为 Static Asset。
- 归一化为每 1,000 次 Admin 页面访问和每 1,000 次门户访问的 Worker invocation。
- 对比 TTFB、LCP（可用时）、失败率、缓存命中、部署版本错配错误。
- 若静态文件占比过低或路由复杂度超过节省收益，停止该实验并保留现状。

**风险与回滚**

- 风险：SPA fallback 或 Worker-first 路由遗漏导致管理页、API、数字订阅或未知路径行为改变。
- 回滚：恢复原来的 `run_worker_first: true`，重新部署需另行授权；不得在本 Plan 中自动部署。

**退出条件**：所有路由验收通过；Worker invocation 有可重复下降；用户可见功能和错误率无回归；成本数据确认节省的是计费请求，而不只是内部 CPU。

### Phase 2 — Observability 采样、保留与脱敏

**目标**：让诊断数据量匹配排障需求，避免 100% 遥测在 Free 每日额度上限下造成后续停采，同时减少日志中的不必要敏感查询信息。

**候选配置**

- 对 Logs 与 Traces 分别测试采样，不把根采样率与子项采样率混淆。
- 起始实验候选：Logs 25%、Traces 5%；若数据量仍接近日额度或错误样本不足，再根据指标调整。比例不是预先批准的生产目标。
- 评估开启 query-string redaction，避免 URL 查询参数进入日志/Trace。先确认业务排障不依赖查询参数内容；不把脱敏等同于删除应用请求中的查询串。
- 采样前保留足够的完整错误请求样本，至少比较 100% 与候选采样窗口内错误类型、状态码、CPU 分布和关键依赖操作可见性。
- 保留结构化错误日志和明确的业务事件；不要为降低遥测数据量而吞掉异常。

**验收**

- [ ] 至少覆盖连续 72 小时和一次高流量/定时 Cron 周期。
- [ ] 日摄入量留有明确安全余量，不在 UTC 日界线前触发 Free 上限停采。
- [ ] 关键错误类型、异常率、超时、R2/D1/KV 失败仍可诊断。
- [ ] 查询串脱敏后，日志不再保留不必要的 URL 参数。
- [ ] 将“当前 Free 额度内的容量优化”和“Paid 超额账单节省”分开报告；没有 Paid 超额账单时不声称直接节省费用。

**回滚**：恢复经审计的原有 sampling rate 与 redaction 配置；恢复 100% sampling 仅在明确需要完整故障取证且确认额度足够时使用。

### Phase 3 — HTTP / Edge Cache 语义优化

**目标**：在保持更新及时性、ETag 正确性和订阅原始字节一致的前提下，减少 Worker CPU、Provider 请求、R2 GET 和重复解压。

**当前发现**

- 普通文件对外返回约 60 秒 Cache-Control；Provider fetch 使用 60 秒 Cloudflare Cache 子请求选项。
- 历史版本有 SHA-256 ETag、304 和一年 immutable Cache-Control；历史 Worker Cache API 查询发生在 Worker 已运行且 D1/KV 版本定位之后。
- 目录和 SPA Preview 目前为 no-store。
- 仅观察到响应头不能证明最终 Cloudflare CDN 已缓存 Worker 响应；必须通过 Cache Analytics/真实响应验证。

**实验顺序**

1. 先确认浏览器、共享缓存、Cloudflare Cache Rules、Workers Cache API 的实际缓存边界与命中情况。
2. 对不可变历史 URL 验证 ETag、304、immutable 路径、Cache API 命中和 R2 读取预算的关系；不得放宽 SHA-256 校验。
3. 对当前订阅文件验证上游固定 Commit/Blob 内容、ETag 转发、60 秒缓存与上游更新传播窗口；只有确认内容寻址稳定、更新语义明确后，才测试更长 TTL。
4. 对目录页评估基于项目索引/版本快照摘要的短时缓存。目录失效策略需绑定项目索引更新，不得缓存过期目录而隐藏新文件。
5. 对 `Vary: Accept` 与 Fetch Metadata 内容协商进行组合测试，防止 HTML 预览与原始 JSON5 响应串缓存。

**候选测试梯度**

- 普通文件：60 秒基线 → 120 秒 → 300 秒。
- 目录页：no-store 基线 → 基于版本/索引版本的 30–60 秒候选。
- 历史版本：保持 immutable 与内容 SHA 不变，重点验证边缘命中、Worker Cache 命中和 R2 读取次数，不随意改变一年缓存策略。

这些 TTL 是实验梯度，不是已批准的生产配置。

**重要成本区分**

- Worker 内部 Cache API 命中依然已经产生入站 Worker invocation；它可以省去后续 D1/R2/CPU 工作，但不消除该 Worker 请求。
- Cloudflare Workers Cache 的 HIT 仍计入 Workers 请求数，只能免去 HIT 对应的 Worker CPU 执行。
- Provider 子请求缓存能减少上游读取，但不能让外部用户请求绕过 Worker。
- 如果通过 Cloudflare 静态资源路由让请求不进入 Worker，才可能同时避免该次 Worker invocation 计费。

**验收**

- [ ] 原始响应字节、Content-Type、ETag 和 304 逻辑一致。
- [ ] 新版本/当前订阅更新后的传播延迟满足维护者确认的 SLA。
- [ ] HTML Preview、原始文件、GKD 客户端和 HEAD 请求互不串缓存。
- [ ] 以同一流量统计 Worker CPU、Provider 请求、KV/D1 操作、R2 GET 和错误率。
- [ ] 只有当总成本下降且新鲜度/正确性通过，才扩大 TTL。

### Phase 4 — KV / D1 / R2 热路径

**目标**：消除已证实的重复读与高扫描查询；不为微小理论收益引入复杂分布式缓存。

**候选排查点**

- 数字订阅文件分发当前先从 KV 读取项目元数据，再读取 Provider 文件；统计同一项目每个请求的 KV 读取是否成为主要消耗。
- 历史版本读取当前需要 D1 版本索引，项目存在时也需要 KV；Worker Cache API 命中并不能跳过前置查找。评估是否能在不破坏一致性和私有边界的情况下减少重复查询。
- 历史 R2 读取前会消费 D1 日预算，R2 miss 后还要读取对象、Gzip 解压、校验 SHA-256。分别测量 R2 miss/hit、解压 CPU、D1 行读写。
- legacy KV 历史快照迁移路径存在 KV list 与逐项读取；检查是否仍有生产数据、是否能通过迁移完成情况逐步减少扫描。
- D1 查询按扫描行数计量；检查查询条件与索引是否匹配，不能仅根据 SQL 返回行数推断成本。
- 不假定 KV 跨键事务、强一致锁或读改写原子性。任何缓存或索引更新必须考虑 Cron/Webhook 并发刷新。

**实施原则**

- 先用 Trace / Analytics / D1 Row Metrics 确认 Top N 热路径。
- 每项优化只修改一个瓶颈，并建立对应单元/集成测试。
- 避免增加多层缓存、短 TTL 抖动、复杂失效广播或新的付费服务，除非实测 ROI 为正。
- 评估 D1 索引时同时检查写入放大和存储成本。
- 保留现有归档预算 fail-closed 约束，不扩大自动预算或启用自动扩容。

**验收**

- [ ] 每 1,000 次同类请求的 KV reads、D1 rows read/written、R2 Class A/B 和 Worker CPU 有对比。
- [ ] 并发 Cron/Webhook 场景无旧项目快照覆盖新数据。
- [ ] 历史版本缺块、缺对象、损坏和 SHA 不匹配时仍明确失败，不返回部分文件、不回退 latest。
- [ ] 读写预算仍按设计工作，限额后拒绝操作的行为不变。

### Phase 5 — R2 分块存储成本 PoC（独立架构门禁）

**背景**：仓库已接受 ADR 0001：所有写入 R2 的文件统一采用分块存储。当前生产代码尚未实现，仍将历史 JSON5 作为完整 Gzip 对象写入 R2。

**目标**：验证分块去重带来的存储节省是否超过新增 R2 操作、D1 元数据、Worker CPU/内存、迁移和维护成本。

**必须先读**

- `AGENTS.md`
- `docs/engineering/architecture-overview.md`
- `docs/adr/0001-r2-chunked-storage.md`

**PoC 必须回答**

- 不同订阅、不同版本之间真实相同内容块的占比。
- FastCDC、固定大小分块或其他算法的候选比较；不预先定案。
- 块大小、压缩算法、Manifest 格式、D1 Schema、引用关系和幂等策略。
- 并发写入/删除时引用登记是否正确；GC 如何证明块已无人引用。
- 完整文件与分块文件的原始字节一致、长度和 SHA-256 校验。
- 缺块、损坏、超时、部分上传、重试、预算耗尽后的行为。
- 旧完整对象迁移、回滚与读写双格式过渡。
- R2 PUT/GET 数量、D1 rows read/written、Worker CPU/内存与物理存储变化。

**硬约束**

- 所有 R2 文件统一分块，不得按文件类型或大小自行建立例外。
- 去重必须基于实际内容哈希/已验证的内容身份，不得仅凭 Git Fork 或仓库传承关系推断。
- R2 Bucket 保持私有，不配置生命周期自动删除；不通过公开域名或公共 Bucket 绕过 Worker 验证。
- 本阶段仅 PoC 和成本评估；具体设计须形成单独 ADR/方案并经维护者确认，不能因为本计划存在就自动开始迁移。

**退出条件**：提交包含真实样本、成本公式、错误恢复测试、迁移/回滚设计的 PoC 报告；若总成本或复杂度不划算，允许停止在 PoC。

### Phase 6 — 实验性能力筛选

只在前面阶段证明仍有明确瓶颈后，才研究：

- Workers Cache 与既有 Cache API 的边界、缓存键、缓存失效和跨版本共享。
- Tiered Cache / Cache Reserve 是否能减少真实源站或 R2 操作；必须核实适用产品、费用与当前套餐。
- 内容寻址静态快照或预计算索引，是否能在保持可更新性的同时绕过 Worker。
- 请求合并（request coalescing）、重复读取合并、Cron 计算预生成。
- Smart Placement 是否改善上游 Provider/API 或 D1 延迟。它主要是延迟/位置优化，不能没有计量数据就宣称节省 Worker 请求费。
- 其他 Cloudflare 新产品、Beta 或实验配置。

每项实验必须有官方文档链接、账户可用性、计费方式、实验流量、失败模式、回滚方式和成本对照。禁止仅因“新”或“实验性”就引入。

## 6. 基准测试与验收指标

### 6.1 归一化指标

至少同时报告：

| 指标                               | 口径                                                                              |
| ---------------------------------- | --------------------------------------------------------------------------------- |
| Worker invocation / 1,000 requests | 分请求路径、分静态/动态请求统计                                                   |
| Worker CPU ms / 1,000 requests     | 分 P50/P95/P99 或平均值及样本量                                                   |
| KV operations / 1,000 requests     | Reads / Writes / Deletes / Lists 分开                                             |
| D1 rows / 1,000 requests           | Rows read 与 rows written 分开                                                    |
| R2 operations / 1,000 requests     | Class A / Class B / bytes stored 分开                                             |
| Observability GB/day               | Logs 与 Traces 采样前后分开                                                       |
| Cache hit ratio                    | 标明具体缓存层，不合并 Cache API、Workers Cache、CDN 与 Provider subrequest cache |
| End-to-end latency                 | P50/P95/P99；同时标明地理位置、冷/热缓存                                          |
| Error rate                         | 2xx/3xx/4xx/5xx、异常类型、样本量                                                 |
| Freshness delay                    | 上游内容变更到订阅用户取到新字节的延迟                                            |
| Total cost / 1,000 requests        | 按实际套餐、计费周期与免费额度计算                                                |

### 6.2 对照方法

- 基线窗口优先 7 天，必要时延长至 30 天，以覆盖 Cron 和工作日/周末差异。
- 在 Preview 使用隔离 KV、D1、R2 与测试数据；生产流量实验必须另行授权。
- 比较组使用同一类请求、相同请求速率、相近地理分布、相同数据版本和相同缓存冷/热条件。
- 每项优化先灰度或小流量，不同时叠加多个变量。
- 对比优化前后每 1,000 次同类型请求成本，并说明免费额度是否抵消实际账单。
- 报告用量单位、时间戳、Cloudflare 计费周期、查询方式、样本数量和异常事件。

### 6.3 通过门槛

- 正确性、安全边界、订阅 API 与历史完整性测试全部通过。
- 不得出现静态资产、SPA、Admin 认证、Webhook 或订阅分发回归。
- 成本改善必须体现在可计费请求/资源操作/CPU/遥测等指标上，不接受仅缓存命中率提升作为成本验收。
- 延迟、错误率和订阅新鲜度不得突破维护者批准的 SLA。
- 无法获得可靠用量或账单证据时，结论必须标为“未证实”，不得计算节省百分比。
- 复杂度、额外付费项和运维负担计入 ROI；ROI 不正时停止该方案。

## 7. 安全、兼容与部署边界

- R2 归档 Bucket 必须保持私有，不能启用 `r2.dev` 公共访问或绑定公共自定义域名绕过应用校验。
- 不配置 R2 生命周期自动删除；归档保留与 GC 必须遵循 ADR 0001。
- 历史订阅必须按固定历史内容返回，SHA-256、原始大小和字节一致性校验不可削弱。
- KV 不具备跨键事务和强一致锁；不得基于普通 KV 缓存建立不可恢复的唯一性或锁语义。
- Admin API 鉴权、Preview/Production 资源隔离、Secret 管理不可放宽。
- 日志脱敏不得影响应用 API 的正常查询参数处理。
- 不把浏览器自报的 Fetch Metadata 当作身份认证。
- 不将 Provider 子请求缓存与外部客户端缓存混为一谈。
- 不把 `Cache-Control` / `s-maxage` 响应头当作 CDN 已缓存的证据。
- 不添加未经评估的依赖、付费套餐、外部日志服务、Queue、Durable Object 或其他新产品。

## 8. 回滚策略

| 变更类型                         | 回滚方式                                            | 回滚后验证                                        |
| -------------------------------- | --------------------------------------------------- | ------------------------------------------------- |
| Static Assets 路由配置           | 恢复原 Worker-first 配置并单独授权部署              | 门户、Admin、API、订阅路径、未知路径与静态资源    |
| Observability sampling/redaction | 恢复上一版已审计配置并单独授权部署                  | Logs、Traces、错误诊断与查询串脱敏状态            |
| HTTP 缓存 TTL / Cache-Control    | 恢复原响应头、TTL 与 Cache key 逻辑                 | ETag、304、原始字节、更新传播、Preview/Production |
| KV/D1 查询与索引                 | 代码版本回滚；Schema 变更必须额外准备向后兼容迁移   | 旧版本可读、并发正确、预算和查询行为              |
| R2 分块 PoC                      | PoC 不改生产数据；正式迁移需单独执行双格式/回滚设计 | 完整旧对象仍可读取，SHA 与长度验证通过            |

任何需部署的回滚都不是本 Plan 的自动动作；先确认影响和目标环境，再按单独授权执行。

## 9. Progress Checklist

### Research / Plan

- [x] 核对仓库的 AGENTS、CLAUDE、CONTRIBUTING、工程标准和 Agent 工作流。
- [x] 核对架构概览、文档规范和 ADR 0001。
- [x] 读取 Worker 路由、订阅分发、Provider、版本归档、KV/D1 存储和相关测试。
- [x] 核对 Wrangler 配置、Vite base、SPA 路由和 CI 质量门禁。
- [x] 只读核实 Cloudflare Worker 当前 Observability 配置及账户级 Observability 限额状态。
- [x] 核对 Cloudflare Workers、Static Assets、Observability、KV、D1、R2 官方计费/路由文档。
- [x] 将已确认事实、待取得用量和候选优化分开记录。
- [ ] 取得真实 7/30 天计费/用量基线。

### Implementation (not started)

- [ ] Phase 1：Static Assets Worker-first 路由 PoC、浏览器与路由验收。
- [ ] Phase 2：Observability 采样和查询串脱敏实验。
- [ ] Phase 3：HTTP / Edge Cache 语义实验。
- [ ] Phase 4：KV/D1/R2 热路径优化。
- [ ] Phase 5：R2 分块存储 PoC、成本与迁移评估。
- [ ] Phase 6：其他实验性能力筛选。
- [ ] 每阶段完成后记录 PR/Commit、测试证据、用量对比、未验证事项和回滚结果。

### Release / Acceptance

- [ ] 汇总每 1,000 次请求的总成本与资源用量对比。
- [ ] 核实性能、错误率、订阅新鲜度、安全性和历史完整性。
- [ ] 对每项未达标或 ROI 不正的实验明确停止/回滚。
- [ ] 由维护者审阅最终结果，决定哪些优化进入独立实施 PR。

状态说明：此文档提交只代表 Plan 已建立；Implementation、Release/Acceptance 项在有代码、部署或实测证据前保持未完成。

## 10. 官方资料

所有资料均于 2026-12-30 核对；计费规则可能继续变化，实施时必须再次核对。

### Workers / Static Assets

- [Workers Pricing](https://developers.cloudflare.com/workers/platform/pricing/)
- [Static Assets — Billing and Limitations](https://developers.cloudflare.com/workers/static-assets/billing-and-limitations/)
- [Static Assets — Configuration and Bindings](https://developers.cloudflare.com/workers/static-assets/binding/)
- [Static Assets — Worker Script Routing](https://developers.cloudflare.com/workers/static-assets/routing/worker-script/)

### Observability

- [Cloudflare Observability Pricing](https://developers.cloudflare.com/observability/pricing/)
- [Workers Logs](https://developers.cloudflare.com/workers/observability/logs/workers-logs/)
- [Workers Traces](https://developers.cloudflare.com/workers/observability/traces/)
- [Workers Observability API](https://developers.cloudflare.com/api/resources/workers/subresources/observability/)

### Storage / Cache

- [Workers Cache](https://developers.cloudflare.com/workers/cache/)
- [Workers KV Pricing](https://developers.cloudflare.com/kv/platform/pricing/)
- [D1 Pricing](https://developers.cloudflare.com/d1/platform/pricing/)
- [R2 Pricing](https://developers.cloudflare.com/r2/pricing/)
- [R2 Public Buckets](https://developers.cloudflare.com/r2/buckets/public-buckets/)

### Repository decisions

- [R2 统一分块存储 ADR](../adr/0001-r2-chunked-storage.md)
- [架构概览](../engineering/architecture-overview.md)
- [工程标准](../engineering/engineering-standards.md)
- [AI Agent 工作流](../engineering/agent-workflows.md)
