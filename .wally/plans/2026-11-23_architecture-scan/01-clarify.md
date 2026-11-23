# 01. Clarify

> 阶段时间：开始 2026-11-23 17:54:55，结束 2026-11-23 17:55:33。

## 目标与成功判据

- 目标：对 `Octop`（远端 `https://github.com/seed30/Octop.git`，基线 `main`）执行代码扫描，产出一套**可视化架构图**，让阅读者能快速理解系统的分层、进程模型、核心调用链、消息/会话流、存储与前端结构。
- 用户输入原文：「进行代码扫描，给我扫描出一个架构图」。
- 成功判据：
  1. 架构图覆盖 5 个视图：① 系统分层（Surface / API / Domain / Harness libs / Storage）；② 进程启动与装配模型（`OctopServer.start()`）；③ 对话消息流（Web / CLI / IM / Cron 四入口 → `HarnessProcessor`）；④ 存储与多用户隔离；⑤ 前端 React SPA 与后端 HTTP/WS 交互。
  2. 图中每个关键节点都能在真实源码中定位到对应模块（在 `02-plan.md` / `03-implement.md` 给出源码锚点路径）。
  3. 产物以 Mermaid 代码块形式增量补充到现有权威文档 `docs/architecture.md`，不改变程序行为、不新建第二份架构文档（避免双轨）。
  4. 纯文档改动：通过 Markdown/Mermaid 代码块结构自检；不触发前端构建；无 UT 可执行的范围如实标注 N/A。
  5. 最终业务文档改动与全部 SOP 产物一并提交（需用户显式授权后才 Commit/Push/MR）。

## 范围、约束与依赖

- 扫描范围：`src/octop/**`（Python 后端）、`dashboard/src/**`（React/TS 前端）、`docs/**`、`README.md`、`AGENTS.md`、`tests/**`（仅作结构参考）。
- 明确不改动：业务源码行为、配置、`AGENTS.md` / `CODEBUDDY.md` / `CLAUDE.md`、`.wally/versions/`（平台内置零侵入规则）。
- 产物目录：`Octop/.wally/plans/2026-11-23_architecture-scan/`（纳入 Git 跟踪，仅 `.wally/local/` 与 `.wally/sop-assessments/` 本地忽略）。
- 流程约束：平台内置默认 SOP `builtin-generic-v1 / 9a980d86b57f9d44`，六阶段 01→06 严禁跳步；`WallyTask: 7e99b136-112e-48cc-b55d-0c46169cace9`。
- 分支约束：当前从基线 `main` 切出独立分支 `feature/architecture-scan`，禁止在基线分支改业务内容。
- Deploy / IT：`execution.json` 三段 command/guide 均为空，任务创建时已自动 `SKIPPED`，不猜测环境。
- 依赖：Python 3.11+ / uv / pytest（仅当存在可执行 UT 时用 `uv run`）；Mermaid 由 Markdown 渲染器原生支持，项目无前端构建步骤。
- 风险等级：**低**。理由：纯文档/图表新增，局部、可逆，不改任何外部契约、接口、数据结构或运行时行为。

## 问题与决策

- 「架构图」形态假设：用户未指定图形格式，按可版本化、可评审的 **Mermaid 代码块** 产出（GitHub / 多数 Markdown 渲染器原生支持），而非二进制 PNG。若用户希望独立图片文件，可在 Plan 前调整。
- 落位决策：仓库已存在权威架构文档 `docs/architecture.md`（含 ASCII 分层图），采用**增量补充 Mermaid 视图**的方式，保留原 ASCII 图与全部正文，不新建 `.wally/docs/` 骨架（符合内置规则 §3）。
- 平台知识库：当前会话未提供知识库 MCP 工具，按内置规则 §3 改用「仓库现有文档 + 源码核实」作为事实来源。
- 业务问题：无阻断性未决项；上述假设已记录，按交互规则继续，不为完成访谈而重复提问。

## 缺陷 / 性能输入（适用时）

不适用：本任务为只读代码扫描 + 架构可视化文档产出，不是 Bug 修复或性能优化，无问题判据 / 基线 / A-B 复现要求。

## 完成结论

目标可验证（5 张图 + 源码锚点 + 落位 docs/architecture.md + 文档结构自检），关键假设已显式记录，无未决业务问题；Deploy/IT 未验证边界已明确。可进入 02 Plan。

## 知识库证据

- 实际读取路径（均已读）：
  - `README.md`（项目定位、技术栈、核心能力、Quick Start）
  - `docs/architecture.md`（现有权威架构文档：分层、进程模型、会话入口、存储、i18n、多智能体交互）
  - `docs/adr/001-single-process-model.md`（单进程、无外部队列决策）
  - `AGENTS.md`（模块边界、硬禁令、运行命令、变更流程）
  - `sop-runtime/builtin/9a980d86b57f9d44/core/*.md`（本任务绑定规则）
- 源码核验：本阶段仅做文档级事实核对（分层、进程模型、会话入口等结论来自上述权威文档），逐模块的源码锚点将在 02 Plan / 03 Implement 中实地读取确认。
- 缺口：无 `/wally-init`，仓库无 `.wally/docs/` 与 `.wally/docs/INDEX.md`；会话未提供平台知识库 MCP。按内置规则 §3 不视为阻断，使用仓库文档 + 源码核实替代。
- 受影响文档：`docs/architecture.md`（计划增量补充 Mermaid 架构视图）；无需更新其它文档，依据：本任务不改动任何运行时行为或 API/CLI 契约。
- 校验结果：已确认 `docs/architecture.md` 为架构事实权威页，落位选择不产生双轨维护。
