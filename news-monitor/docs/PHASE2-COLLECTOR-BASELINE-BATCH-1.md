# Phase 2 旧 Collector 基线 — Batch 1

日期：2026-08-08

分支：`codex/feature-phase-2-collector-migration-batch-1`

状态：基线冻结；canonical 对账契约已固定；旧 Collector 继续运行

## 作用

本文固定第一批迁移对账所依赖的旧 Python 行为。它不是停机、切流或部署指令。

Batch 1 包含：

- CNBC Top News
- MarketWatch
- WSJ Markets
- Seeking Alpha Market Outlook
- CNBC Economy

Nikkei Asia 因本次 20 秒可达性探测超时暂缓；ZeroHedge 因旧端为 Playwright、新端为 RSS 暂缓。

## 旧端权威行为

- `NewsScheduler._heartbeat_tick()` 每分钟并发调用 RSS 等七类 Collector，并对每类设置超时和异常隔离。
- `RSSFetcher.fetch_single()` 每源最多读取最新 20 条，要求 title 和 link，清理 summary HTML 并截取 500 字。
- 发布时间缺失或解析失败时使用当前时间。
- `DedupManager` 会规范化 URL、去标题突发前缀，并执行内容、批内和可选语义去重。
- 核心源健康监控包含 `rss`，连续错误周期会形成 stall/recovery 事件。

## 对账期间冻结项

- 不修改 `config/sources.yaml` 中上述 5 个源的 URL、名称、分类或 delay。
- 不修改 RSS heartbeat 频率、每源 20 条上限、User-Agent、超时和去重阈值。
- 不停止、缩容或重启旧 Collector 来配合新端。
- 不把旧端输出改接到 Go 的生产 MySQL/Redis 链路。
- 旧端继续作为可用性和完整性的比较基准；影子失败不得影响其调度。

## 对账导出要求

后续实现仅可增加无副作用的观测数据，至少包含：

- `collector=python`、canonical source id、raw source name
- 抓取时间、发布时间、raw URL、canonical URL
- raw title、规范化 title、summary hash
- fetch/parse/dedup/accept 结果及过滤原因
- HTTP/解析错误和耗时

观测输出必须与生产状态隔离，不包含密钥、cookie、通知 token 或用户投资数据。

## Canonical 对账口径

Batch 1 的权威契约位于 `pwa-push/backend/contracts/collector/source_identity.v1.json`。旧 Collector 不修改现有 `DedupManager` 或用户可见 source；未来的隔离导出器读取该契约，把旧 display name 映射为 canonical source id。

URL 对账规则与旧端现有意图对齐：移除 fragment，以及 `utm_*`、`ref`、`source`、`fbclid`、`gclid` 参数；同时统一 scheme/host 大小写、移除默认端口并排序其余 query 参数。导出必须同时保留 raw URL/source，规范化失败不得静默丢弃。

## 退出条件

本仓库在 Batch 1 完成 24 小时对账后也不会自动停用任何源。关闭对应 Python Collector 必须等待跨仓对账报告、回滚演练和独立生产审批。
