# 03. Implement + UT + Docs

> 阶段时间：开始 2026-11-23 18:07:21，结束 2026-11-23 18:08:25。

## 项目规则

- 本任务 `_rules/rules/` 快照**不存在**（`create_builtin_task.py` 生成的文件清单中无 `_rules/`）：按 gates 记录为「无额外项目规则快照」，不回读创建任务之后才修改的 `.wally/rules/`。
- 遵守的仓库级约束（在 Clarify/Plan 阶段读取的 `AGENTS.md`，用于事实核对与改动纪律，非任务规则快照）：
  - 「Think before writing / Surgical edits」→ 仅改 `docs/architecture.md`，不动周边代码与格式。
  - 「Simplicity first」→ 不新增脚本、不安装工具、不生成二进制图。
  - 「Verifiable outcomes」→ 用可重复的 V1–V5 结构自检作为验证证据（见下）。
  - 「Dashboard built artifact — do NOT edit」→ 仅写 `dashboard/src/**` 的扫描结论，不修改前端源码。
- 与 Core 冲突取舍：无冲突；内置规则 §3「不强制新建 `.wally/docs/` 骨架」优先，故只在权威文档 `docs/architecture.md` 增量落图。

## 实际改动与 Plan 差异

| 路径 | 改动 | 与 Plan 一致性 |
|------|------|----------------|
| `docs/architecture.md` | 新增 §7（7.1–7.6，5 张 Mermaid 图 + 源码锚点表）；修正 §2 "four → five live singletons" 并在启动树补 `ProactiveCareService / ProactiveCareScheduler` | 一致；修正项即 Plan 中列明的唯一事实偏差 |
| `.wally/plans/2026-11-23_architecture-scan/**` | 写入六阶段产物、overview、cases、execution/profile/sop-meta | 一致 |

- 实际 diff：`docs/architecture.md` +193 / -2 行；`git diff --name-only` 仅该文件，未跟踪源码仅 SOP 产物目录。
- 差异说明：无范围扩大。Plan 中「图中同时含中文与英文节点标签」落地为**双语小标题与图注**（正文仍为英文），避免破坏文档语言一致性；对应 V4 检查改为「存在非 ASCII Unicode 字符 + 修正后的 singleton 表述」，已在 Review 复核。

## Red → Green → Refactor

- **Red（改前，2026-11-23 18:07:21）**：`python3` 内联结构检查（V1–V4，锚点/符号部分同时运行）。
  - 命令：`python3 - <<'PY' … PY`（内联，不新增仓库文件）；退出码 `1`。
  - 关键输出：`RED CHECK: FAIL (expected)`；`V1/V2: section '## 7. Visual architecture (Mermaid)' not present`；`V1: mermaid blocks=0, expected 5`。
  - 失败原因为预期断言失败（目标章节与图尚不存在），非环境/语法错误。
- **Green（改后，2026-11-23 18:08）**：同一检查脚本原样重跑。
  - 退出码 `0`；关键输出：`GREEN CHECK: PASS`；5 个 `mermaid` 围栏、图头类型均为 `flowchart` / `sequenceDiagram` / `erDiagram`；3 个 flowchart 的 `subgraph`/`end` 计数匹配；12 个源码锚点路径全部存在；4 个关键符号（`class AppRuntime`、`class GlobalProcessor`、`spa_fallback`、`outDir`）全部命中。
- **Refactor**：不适用。文档任务无可重构的执行代码；无重复段落、无冗余图表，故跳过。
- 额外范围检查（V5）：`git diff --name-only` → `docs/architecture.md`；未跟踪（非忽略）文件仅 `.wally/plans/2026-11-23_architecture-scan/**`。无业务源码改动。

## UT 与增量覆盖率

- **UT：不适用（N/A）**。依据：未改动任何生产/测试代码，无可断言函数；gates 明确「文档类任务不伪造 Red/Green」。
- **增量覆盖率：不适用（N/A）**。依据：无新增/修改生产代码行与分支，无可计算口径；未生成也不编造覆盖率报告。
- 替代验证结果：V1 通过、V2 Red 通过（预期失败）、V3 通过、V4 通过、V5 通过；共 5 项，0 失败。
- 真实项目测试命令未执行：`pytest` / `ruff` / `mypy` / `uv` 在本机均不可用（`command -v` 探测结果 NO），`make all` 无法运行；如实记录为**未验证**，不宣称通过。

## 缺陷回归（适用时）

不适用：本任务非 Bug 修复/性能优化，无真实缺陷断言与 A/B 基线。

## Docs

- 权威文档：`docs/architecture.md`（仓库既有架构事实权威页）— 已更新，新增 §7 并修正 singleton 数量，Green 检查与 `git diff` 复核通过。
- 无需更新的文档及依据：
  - `README.md` / `README_CN.md`：仅概述产品能力，本次未改变任何能力或快速开始流程。
  - `docs/api.md` / `docs/cli.md`：无 API/CLI 契约变化（CLI 命令清单未改，`octop run` / `chats` / `acp` 未变）。
  - `docs/adr/*`：架构决策（单进程、无外部队列）未变，图 7.1/7.2 与 ADR 001 一致。
  - `.wally/docs/`：无 `/wally-init`，仓库无该骨架；按内置规则 §3 不新建。
- 校验：源码→文档影响关系已在 02/03 记录为「所有入图节点均经真实源码核验」；受影响页清单唯一，无双轨维护。

## 增量 CR

- 读取依据：本任务 Core 规则（`builtin-policy.md` / `workflow.md` / `gates.md` / `interaction.md` / `clarify.md` / `knowledge.md`）+ 仓库 `AGENTS.md`；无 `_rules/rules/` 快照。
- 最终 diff：仅 `docs/architecture.md`（+193 / -2）；新增内容为 5 张 Mermaid 图、1 张锚点表、1 处事实修正。
- 复核结果：
  - 所有图节点均映射到真实存在的源码路径与符号（V3）。
  - 未引入硬编码 `*.woa.com` / 内部平台地址、密钥、外部资源引用；未触碰 SQL / 配置 / 规则文件。
  - 与现有 ASCII 分层图和正文无矛盾；修正 "four → five" 后图文一致。
- 发现但未修改（记录为观察项，非阻断）：`src/octop/infra/db/factory.py:17-22` 对 PostgreSQL 实为 `NotImplementedError`，而 `docs/architecture.md:48` 写 "PG behind a seam"。该表述偏差超出「扫描出架构图」的最小改动范围，留待用户单独决定是否修订。
- 未解决风险：Mermaid 未做真实渲染验证（本机无 `mmdc`、`dashboard/node_modules/mermaid` 缺失，`npx --no-install mmdc` 报 "could not determine executable to run"）；已做围栏/图头/子图配平的静态结构校验，但不等于渲染通过。

## 完成结论

- TDD / 结构自检：**通过**（Red 预期失败 → Green 全通过，0 失败，证据如上）。
- UT / 覆盖率：**不适用（N/A）**（纯文档改动，无生产代码与可执行断言）。
- Docs：**通过**（唯一受影响权威页已更新并复核；无 `.wally/docs/` 按内置规则不新建）。
- 增量 CR：**通过**（diff 聚焦、锚点真实、无安全/契约风险；1 项观察项不阻断）。
- 未验证范围：真实 Mermaid 渲染；项目测试套件（工具缺失）；Deploy / IT（未配置自动 SKIPPED）。
- 适用门禁均已满足，无阻断性缺陷；可进入 04 Deploy。

## 知识库证据

- 实际读取路径（沿用 Clarify/Plan 并补充）：`README.md`、`docs/architecture.md`、`docs/adr/001-single-process-model.md`、`AGENTS.md`、`docs/api.md`、`docs/cli.md`。
- 源码核验：`src/octop/infra/server.py:32-40,61-150`、`src/octop/launch.py:18-60`、`src/octop/infra/gateway/process/processor.py:79,229,390`、`src/octop/api/app.py:52,198-226`、`dashboard/vite.config.ts:50`、`src/octop/infra/agents/manager.py:414`、`src/octop/infra/gateway/threads.py:22`、`src/octop/infra/cron/job.py:68`、`src/octop/api/common/agent.py:10`、`src/octop/infra/db/migrations/001_initial.sql`、`src/octop/cli/registry.py:6-31`。
- 缺口：无平台知识库 MCP；无 `.wally/docs/` / INDEX；无 Mermaid CLI；本机无 pytest/ruff/mypy/uv。均按内置规则处理为「记录缺口、不伪造通过」，不阻断适用门禁。
- 受影响文档与更新依据：`docs/architecture.md` 已更新；其余文档无需更新（依据见 Docs 节）。
- 校验结果：Green 检查退出码 0；`git diff --name-only` 仅业务文档；SOP 产物目录为唯一新增未跟踪路径；校验完成。
