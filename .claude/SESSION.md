# 当前工作状态

> 最后更新: 2026-08-13。管线**已暂停**（容器 Exited），Futu 已彻底断开（进程停 + 16G 日志清 + 代码无 Futu）。

## 🆕 待 V2 读取

> 来自 V1 的 spec 交接。

| 日期 | Spec 文件 | 说明 |
|------|----------|------|
| — | 当前无待交接 | —

---

## ⏸️ 当前部署状态（管线已暂停）
- **ECS 生产**: 容器 **Exited（暂停中）**，等用户「继续」→ `docker compose up -d` 启动
- **代码**: `4d0c53e`（无 Futu）已部署，新镜像已构建
- **LLM 供应商**: DeepSeek 唯一，v4-pro (核心评估) + v4-flash (噪音过滤)
- **Futu OpenD**: ❌ 已彻底停掉 — 进程 kill + 16G 日志删除 + 代码禁用（futu.enabled=false + fund_flow.enabled=false）
- **磁盘**: 55%（曾 100% 满，元凶是 Futu OpenD 16G Log）
- **Watchdog**: 分源健康检查 — 核心源(Finnhub/Twitter/RSS)连续 3 周期连接错误 → 告警（futu 已剔除）

## 📱 推送门槛
- **Geo-tier**: 非美宏观 ×0.25 基本不推
- **Graham 审查**: 5 问题清单降级/拦截噪音
- **手机**: 战略规则 > 宏观≥92 > CRITICAL
- **TG**: IMPORTANT 阈值 0.50，每周期封顶 4 条

## 🔧 最近完成
- **暂停管线 + 彻底停 Futu**（`4d0c53e`）: 代码禁用（futu.enabled + fund_flow.enabled）+ 停 OpenD 进程 + 删 16G 日志 + 磁盘 100%→55%
- Watchdog 分源健康检查（scheduler 分源计数 + watchdog source_stall 检测）
- 区分连接错误 vs 健康空返回（避免假阳性）

## ⚠️ 踩坑记录
- **磁盘被 Futu OpenD 日志撑满**（`/root/.com.futunn.FutuOpenD/Log` 16G）→ 镜像构建失败（playwright install exit 100）
- **deploy-main.sh 故意不碰 config/*.yaml** → settings.yaml 改动不手动 checkout 会静默失效
- Futu OpenD 僵死：每 1-2 天发作一次，进程存活+LISTEN 但 SYN 无响应
- Watchdog 盲区：只看总量→4 个 scraper 活着就 HEALTHY，其他源全死不告警
- 容器长运行（25h+）→ Playwright Chromium 上下文损坏 + HTTP 连接池耗尽
- **Pushover 凭证校验 400**（2026-08-14 关机检查发现）: verify_env 调 users/validate.json 对两个 user key 都返回 400 → token 可能失效，恢复运行前需核实/更新（管线暂停中暂不影响）
