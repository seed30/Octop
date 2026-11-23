# 02. Plan

> 阶段时间：开始 2026-11-23 18:03:19，结束 2026-11-23 18:03:48。

## 方案与改动范围

基于真实源码扫描（路径与行号见文末「知识库证据」），最小改动清单：

| # | 文件 | 改动 | 理由 |
|---|------|------|------|
| 1 | `docs/architecture.md` | 新增 `## 7. Visual architecture (Mermaid)`，含 5 张图 + 源码锚点表；并把 §2 的 "four live singletons" 更正为 "five live singletons" | 图中的 `AppRuntime` 实际有 5 个字段（`server.py:32-40`），原文与源码不符；扫描发现的唯一事实偏差，顺手修正以保证图文一致 |
| 2 | `.wally/plans/2026-11-23_architecture-scan/**` | 写入 01–06 阶段产物、overview、cases、profile/sop-meta/execution.json | 平台内置 SOP 要求，随业务改动一并提交 |
| — | 业务源码 / 配置 / 规则文件 | **不改动** | 本任务为只读扫描 + 架构可视化，零侵入内置规则 |

- 5 张图：① 系统分层与依赖方向；② 单进程启动装配（`OctopServer.start()` 顺序）；③ 四类会话入口 → `GlobalProcessor` → `AgentManager.stream()` 消息流（sequenceDiagram）；④ 存储与多用户行级隔离（erDiagram + 说明）；⑤ 前端构建产物 → FastAPI SPA fallback 的交付链（flowchart）。
- 依赖：无新增运行依赖。Mermaid 已是前端依赖（`dashboard/package.json`: `mermaid ^11`）；GitHub/GitLab Markdown 原生渲染 Mermaid 代码块。
- 风险等级：**低**（纯文档、可逆、不改外部契约/接口/数据结构/运行时行为）。
- 新增/修改文件总量：2 个路径（1 个业务文档 + 1 个 SOP 产物目录）。

## 调用链与兼容性

本任务不修改任何运行时代码，仅描述既有链路，无状态机、fallback/retry、多终态出口、副作用时机或协议/数据变更。图中将准确反映以下已核实的真实链路：

1. **启动链**：`cli/main.py` (`octop run`) → `cli/commands/run.py` → `launch.py:18 run_foreground()` → `infra/server.py:61 OctopServer.start()`（PathLayout → config → DB → migrations → SharedServices → JWT secret → Expert/Subagent catalog → PluginManager → AgentManager → Gateway.boot → CronManager → ProactiveCare → UserManager → `AppRuntime`）→ `api/app.py:52 build_app()` → uvicorn serve。
2. **消息链**：Web `chat/ws.py:33 dashboard_chat_ws` / CLI `CliChannel` / IM `ChannelManager` / Cron `job.py:68 CronJob.run → Gateway.push_text_from_session` → `gateway/process/processor.py:79 GlobalProcessor`（`__call__` :229 / `iter_turn_chunks` :390）→ `infra/agents/manager.py:414 AgentManager.stream` → WebSocketHub / CliHub / IM channel 推送。session key 由 `infra/gateway/threads.py:22 make_key` 生成，格式 `<aid>:<channel>:<subject>:<dm|group>`。
3. **前端交付链**：`dashboard/vite.config.ts:50 outDir=../src/octop/dashboard` → wheel 打包 → `api/app.py:198-226 spa_fallback()` 同源托管；React `main.tsx → App.tsx → routes/index.tsx → pages/* → api/request.ts` 经 `/api` HTTP + WS 访问后端，SPA 从不直接读 DB/Python 模块。
4. **存储与隔离**：单 SQLite `~/.octop/octop.db`（WAL），`migrations/001_initial.sql` 定义 19 张表；`agents.user_id` 行级归属 + `api/common/agent.py:10-43 assert_agent_owner/access`（admin bypass）+ repos 的 `WHERE user_id = ?`。
5. **回滚方案**：文档改动回滚 = `git revert` 对应提交或删除 §7 新增块并还原 "five → four" 那一行；无数据迁移、无环境状态，回滚零风险。

## UT 设计

- **UT 对生产代码：不适用（N/A）**。依据：本任务不改任何生产/测试代码，无可执行断言目标；gates 明确「文档类任务不伪造 Red/Green」。
- 替代验证：设计 **文档结构自检 V1–V5**（用本机 `python3` 内联脚本执行，不新增仓库脚本）：
  - **V1（正向/结构）**：`docs/architecture.md` 含新增 §7；Mermaid 围栏成对（```mermaid 与 ``` 数量匹配）；每张图含 `flowchart` / `sequenceDiagram` / `erDiagram` 头。
  - **V2（逆向/Red）**：改动前运行同一脚本应失败（§7 不存在、锚点表缺失）——记录真实失败输出作为 Red，不伪造。
  - **V3（边界/锚点）**：锚点表引用的每个源码路径在磁盘上存在；关键符号（`AppRuntime`、`class GlobalProcessor`、`iter_turn_chunks`、`spa_fallback`、`AgentManager`、`outDir`）在对应文件中可 grep 到。
  - **V4（异常/Unicode）**：图中同时含中文与英文节点标签，验证 Unicode 标签写入与读回一致；检查无空标题、无未闭合子图 `end`。
  - **V5（范围约束）**：`git diff --name-only` 仅包含 `docs/architecture.md` 与 `.wally/plans/**`，确认零业务源码改动。
- 执行顺序：V2（Red，改前）→ 实现 → V1/V3/V4/V5（Green，改后）。记录真实命令、退出码、关键输出。

## IT 设计（六步适用）

- `execution.json` 的 `it.command` 与 `it.guide` 均为空 → 任务创建时已自动 `SKIPPED`（0s / 0 轮，决策时间非执行时间）。本阶段不设计、不执行 IT 用例，不猜测环境。
- 未验证边界：未在真实 `octop run` 环境对图做运行时观测验证；架构图反映静态源码结构。缺陷 A/B 与性能统计：不适用（非 Bug/性能任务）。

## 风险与完成结论

- 关键设计决定：Mermaid + 源码锚点表；图与文字并存不替换原文；仅修正扫描发现的 1 处事实偏差（singleton 数量）。
- 未覆盖边界：运行时动态行为（线程/异步调度细节、LLM Provider 实际调用）不在静态扫描范围内，图中不作超出源码的表述。
- 授权需求：Commit / Push / 创建 MR 前须取得用户明确授权；创建 MR 后给出完整可点击链接。
- 兜底：Mermaid 若当前环境无法渲染校验，退化为围栏结构 + 锚点存在性校验，并如实记录未渲染验证。
- 适用验证（V1–V5）已先于实现设计完成；Plan 通过，可进入 03 Implement。

## 知识库证据

- 实际读取（本阶段新增 + 沿用 Clarify）：
  - 权威文档：`docs/architecture.md`（完整）、`docs/adr/001-single-process-model.md`、`README.md`、`AGENTS.md`、`docs/api.md`/`docs/cli.md` 章节结构（由 Explore 读取）
  - 源码核验（关键锚点，亲自复读确认）：
    - `src/octop/infra/server.py:32-40`（`AppRuntime` 五字段）、`:61-150`（`start()` 顺序）、`:44-54`（`__init__`）
    - `src/octop/launch.py:18-60`（`run_foreground`：`OctopServer.start` → `build_app` → uvicorn）
    - `src/octop/infra/gateway/process/processor.py:79`（`GlobalProcessor`）、`:126`（`on_reply`）、`:229`（`__call__`）、`:390`（`iter_turn_chunks`）——**源码中不存在 `HarnessProcessor` 类**，图中统一使用真实类名 `GlobalProcessor`
    - `src/octop/api/app.py:198-226`（`spa_fallback` 同源托管）、`:52`（`build_app`）
    - `dashboard/vite.config.ts:50`（`outDir` = `../src/octop/dashboard`）
    - `src/octop/cli/registry.py:6-31`（CLI 命令：实为 `chats` 而非 `chat`）
    - `src/octop/infra/db/migrations/001_initial.sql`（19 张表）、`src/octop/infra/db/factory.py:17-22`（PostgreSQL 分支 `NotImplementedError`，与文档 "PG behind a seam" 存在表述偏差——本次不改此句，仅在 03 记录为未改动的观察项）
  - 测试/命令：`Makefile:167-229`（`all` = lint+typecheck+test；`test` = `pytest -m "not live"`）、`pyproject.toml:180-185`（仅 `live` marker）、`AGENTS.md:52`（`uv run pytest`）
- 工具探测（本机 `command -v`）：`python3` YES、`node` YES、`npm` YES；`pytest` / `ruff` / `mypy` / `uv` / `mmdc` **NO**。因此 UT 采用上述 python3 内联结构自检；不安装额外客户端，不伪造 make/uv 结果。
- 缺口：无 `.wally/docs/` / INDEX；无平台知识库 MCP；Mermaid CLI 未安装，无法本地渲染成图片，按内置规则不视为阻断。
- 受影响文档：`docs/architecture.md`（唯一业务文档）；其它文档无需更新，依据：无 API/CLI/配置行为变化。
- 校验结果：所有入图节点均已在真实源码中定位；scan 与文档的 2 处偏差已识别（singleton 数量 → 本次修正；PG "seam" → 记录不改）。
