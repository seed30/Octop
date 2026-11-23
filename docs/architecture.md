# Architecture

Octop is a self-hosted AI assistant platform for multiple users and agents,
delivered as a single Python process.
It glues three reusable libraries — `harness-agent` (LangGraph-based
chat runtime), `harness-gateway` (IM channel pipeline), and a React
+ TypeScript dashboard — into one wheel that ships with a CLI, an
HTTP/WebSocket API, and a web UI.

> Looking for the contributor-facing navigation guide (module boundaries,
> change workflow, hard bans)? See [AGENTS.md](../AGENTS.md) at the repo
> root. This document is the **human-readable** overview; AGENTS.md is
> the **agent-facing** handbook.

## 1. Layering

```
┌──────────────────────────────────────────────────────────────────┐
│  Surface          │  Dashboard (React)   CLI (click)   HTTP API │
├──────────────────────────────────────────────────────────────────┤
│  API layer        │  FastAPI routers       WS / SSE / JSON        │
├──────────────────────────────────────────────────────────────────┤
│  Domain layer     │  AgentManager   Gateway   GlobalProcessor     │
│                   │  CronManager    UserManager   SharedServices │
├──────────────────────────────────────────────────────────────────┤
│  Reusable libs    │  harness-agent   harness-gateway            │
├──────────────────────────────────────────────────────────────────┤
│  Storage          │  SQLite (~/.octop/octop.db)  + file workspaces│
└──────────────────────────────────────────────────────────────────┘
```

The whole stack is one process. There is no separate worker, no
external queue, no required external services beyond whatever LLM
provider the user configures.

## 2. Process model

`OctopServer.start()` wires the runtime tree in dependency order. The
composition root lives in `src/octop/infra/server.py`; FastAPI/uvicorn
is attached from `src/octop/launch.py` (the only module that may import
both `infra/server` and `api/app`).

```
OctopServer.start()
 ├─ PathLayout.from_env()            (root + DB + secrets dirs)
 ├─ load_config(config.json)        (env overrides on top)
 ├─ open_database()                  (SQLite WAL today; PG behind a seam)
 ├─ run_migrations()                 (infra/db/migrations/*.sql, versioned)
 ├─ SharedServices (repos + factories)
 ├─ WizardTokenStore                 (5-min TTL setup tokens)
 ├─ ExpertCatalog  / SubagentCatalog (bundled MD libraries)
 ├─ PluginManager.load_installed()   (~/.octop/plugins/*)
 ├─ AgentManager (global registry — one per process)
 │    └─ for each agent row: builds HarnessAgentRuntime on demand
 │       ├─ HarnessAgent (LangGraph)
 │       ├─ GlobalProcessor (slash dispatch + chunk projection)
 │       └─ BackendWorkspace (filesystem or remote storage adapter)
 ├─ Gateway                         (IM channels + WS hub + cron trigger source)
 │    ├─ ChannelManager (one per agent that has a channel row)
 │    └─ WebSocketHub  (dashboard + CLI channel)
 ├─ CronManager (process-wide APScheduler)
 ├─ ProactiveCareService / ProactiveCareScheduler (proactive push)
 └─ UserManager (auth + per-user lookups)
```

The `AppRuntime` dataclass holds the five live singletons that
`api/routers/*` reach via `server.app_runtime.<thing>`: `agent_registry`,
`gateway`, `cron_manager`, `user_manager`, and `proactive_scheduler`.

### Per-user isolation

Every request is authenticated via JWT and resolved to a `User` row.
Agent ownership is enforced at the **row** level (`agents.user_id`
matched against the caller; admin bypass allowed) — there is no longer
a separate per-user `AgentManager`. The single global registry
dispatches to whichever harness runtime matches the row, which keeps
admin tooling (`/api/admin/*`) and cross-user diagnostics simple.

The dashboard always talks to Octop over `/api` HTTP/WebSocket; the
React SPA never imports a Python module and never opens the SQLite
file directly.

## 3. Conversation surfaces

Three surfaces share the same agent runtime:

| Surface | Wire | Session key (default) | Notes |
|---------|------|-----------------------|-------|
| Web UI | WebSocket `/api/agents/{aid}/chat/ws` | `<aid>:dashboard:<user_id>:dm` | Dashboard turn endpoint |
| CLI | Embedded `OctopServer` (REPL) or WebSocket | `<aid>:cli:<user_id>:dm` | `octop chats send` / `chats repl` |
| IM channel | gateway `ChannelManager` | `<aid>:<channel_kind>:<platform_session>:<dm\|group>` | See `infra/gateway/process/message_keys.py` |
| Cron job | APScheduler trigger → `Gateway.push_text_from_session` | row's `session_key` (defaults to `dashboard_key` of the owner) | `task_type=text\|agent` chooses direct-push vs run-AI-then-push |

`thread_id` itself encodes no origin; origin is a column on
`chat_sessions` / `threads`. Thread reuse / archival is a row update —
see `infra/gateway/threads.py` for the full state machine.

> **Streaming chat is now WebSocket.** Legacy SSE on
> `POST /api/agents/{aid}/chat/stream` has been replaced by a
> bidirectional WS endpoint that lets the dashboard also send
> slash/`/compact` mid-turn. `POST /api/agents/{aid}/chat/hitl/resume`
> is the one route that still uses SSE — it streams the resumed turn
> back to the client.

## 4. Storage

A single SQLite file at `~/.octop/octop.db` holds users, agents,
providers, channels, cron jobs, chat sessions, audit log, and the
JWT secret. Migrations live in `src/octop/infra/db/migrations/`. The
wheel ships the built dashboard SPA, so the entire stack is one
`pip install`.

Per-agent workspace files (Markdown, skills, expert templates) are
read and written through the agent's `BackendWorkspace`
(`octop.infra.backend` → `harness_agent.backends`). The default
backend is a `filesystem` adapter rooted at
`~/.octop/agents/<agent_id>/`; remote backends (S3, COS) are mounted
on top of the same root_dir and the Octop service never reads
content files via `Path.write_text` / `read_text` (see
[agent-backend-file-io.md](./agent-backend-file-io.md) for the full
rules). Checkpointing, langgraph state, and the
`sessions/*.jsonl` fallbacks stay on the local workspace dir because
they are harness-managed.

## 5. Internationalization (i18n)

Server-owned strings (slash replies, IM status, API error messages,
tool display names, CLI output) come from the bundles in
`src/octop/i18n/{en,zh}.json` and helpers under
`src/octop/i18n/domains/`. Locale resolution lives in
`infra/utils/locale.py`: stored user preference → `Accept-Language`
header → channel-type hint. The dashboard mirrors the codes under
`dashboard/src/locales/{en,zh}.json → apiErrors.*` and may hydrate
tool labels from `GET /api/i18n/tools`.

## 6. Multi-agent interactions (harness teams)

`@Agent` and `ask_agent` flow through the harness `TeamManager`
(InboxManager + GlobalProcessor) — see
[agent-interop-mailbox.md](./agent-interop-mailbox.md) for the queue
contract and [agent-call-agent.md](./agent-call-agent.md) /
[agent-delegation.md](./agent-delegation.md) for the two user-side
entry points. Octop's `GlobalProcessor` implements the
`TeamProcessor` protocol so replies land back in the parent thread
checkpoint and are pushed to the dashboard / IM channel by
`on_reply`.

## 7. Visual architecture (Mermaid) / 架构图

The diagrams below are generated from a **static source scan** of this repository.
They visualise the text in sections 1–6; every node group maps to a real source
path in the anchor table at the end of this section. They are not runtime traces:
dynamic scheduling and LLM-provider behaviour are out of scope.

### 7.1 System layers and dependency direction / 分层架构

```mermaid
flowchart TB
  subgraph SURF["Surfaces"]
    DASH["Web Dashboard - React 18 SPA"]
    CLI["CLI - octop run / chats / acp"]
    IM["IM Channels - Feishu, DingTalk, QQ, Discord, WeCom"]
    EXT["Programmatic HTTP / SSE / WS"]
  end
  subgraph APIL["API layer - src/octop/api"]
    FA["FastAPI build_app()"]
    AUTH["JWT middleware + deps"]
    RTR["Routers: chat WS, agents, cron, admin, ..."]
  end
  subgraph DOM["Domain layer - src/octop/infra"]
    AM["AgentManager - global registry"]
    GW["Gateway: GlobalProcessor, ChannelManager, WebSocketHub"]
    CRON["CronManager - APScheduler"]
    UM["UserManager"]
    PRO["ProactiveCareScheduler"]
  end
  subgraph LIB["Harness runtimes - external libraries"]
    HA["harness-agent - LangGraph runtime"]
    HG["harness-gateway - IM channel bridge"]
    HM["harness-memory - hierarchical recall"]
    HB["harness-browser - CDP automation"]
  end
  subgraph STO["Storage - ~/.octop"]
    DB[("octop.db - SQLite WAL, 19 tables")]
    FS[("Agent workspaces - files / S3 / COS")]
  end
  DASH -->|HTTP + WebSocket| FA
  CLI -->|in-process app| FA
  IM --> HG
  EXT --> FA
  FA --> AUTH
  AUTH --> RTR
  RTR --> AM
  RTR --> GW
  RTR --> CRON
  RTR --> UM
  RTR --> PRO
  AM --> HA
  GW --> HG
  HA --> HM
  HA --> HB
  AM --> DB
  GW --> DB
  CRON --> DB
  UM --> DB
  PRO --> DB
  HA --> FS
  GW -->|WS frames| DASH
```

### 7.2 Single-process startup / 进程启动装配

```mermaid
sequenceDiagram
  autonumber
  participant U as Operator
  participant C as cli/main.py + run.py
  participant L as launch.py run_foreground
  participant S as infra/server.py OctopServer.start
  participant D as SQLite + migrations
  participant R as Domain singletons
  participant A as api/app.py build_app
  participant V as uvicorn
  U->>C: octop run --host --port
  C->>L: run_foreground_blocking(...)
  L->>S: OctopServer() then await start()
  S->>D: load_config, open_database, run_migrations
  S->>S: SharedServices, JWT secret, catalogs, plugins
  S->>R: boot AgentManager, Gateway, CronManager, ProactiveCare, UserManager
  R-->>S: AppRuntime with 5 singletons
  S-->>L: started
  L->>A: build_app(srv)
  A-->>L: FastAPI app - routers, JWT, SPA fallback
  L->>V: serve host, port, TLS listen plan
  V-->>U: http://127.0.0.1:8088
```

### 7.3 Conversation message flow / 四类会话入口消息流

All four surfaces converge on `GlobalProcessor` (the concrete message processor;
there is no class named `HarnessProcessor`). Session keys are built by
`infra/gateway/threads.py:22 make_key()`.

```mermaid
sequenceDiagram
  autonumber
  participant SRC as Web WS / CLI / IM / Cron
  participant CH as api + gateway channels
  participant P as GlobalProcessor
  participant AM as AgentManager.stream
  participant H as harness-agent LangGraph
  participant OUT as WebSocketHub / CliHub / IM channel
  SRC->>CH: inbound message or cron trigger
  Note over CH: session_key = agent:channel:subject:dm-or-group
  CH->>P: InboundMessage
  P->>P: slash dispatch, thread lookup, audit
  P->>AM: stream request with session_key
  AM->>H: run turn - LLM, tools, memory
  H-->>AM: chunk stream
  AM-->>P: turn chunks
  P-->>CH: projected MessageEvent or chunk dicts
  CH-->>OUT: push reply
  OUT-->>SRC: WS frames, CLI output, IM reply, or proactive push
```

### 7.4 Storage and per-user isolation / 存储与多用户隔离

One SQLite file at `~/.octop/octop.db` (WAL). Ownership is row-level:
`agents.user_id` plus `assert_agent_owner` / `assert_agent_access` in
`api/common/agent.py:10-43` (admin bypass), and `WHERE user_id = ?` in repos.

```mermaid
erDiagram
  USERS ||--o{ AGENTS : owns
  USERS ||--o{ SESSIONS : has
  AGENTS ||--o{ SESSIONS : scopes
  AGENTS ||--o{ CHANNELS : binds
  AGENTS ||--o{ CRON_JOBS : schedules
  SESSIONS ||--o{ THREADS : contains
  USERS {
    string id PK
    string role
  }
  AGENTS {
    string id PK
    string user_id FK
  }
```

### 7.5 Frontend-to-backend delivery / 前端到后端交付链

The Vite build writes into `src/octop/dashboard`, which is bundled into the
Python wheel and served same-origin by the FastAPI `spa_fallback` catch-all.

```mermaid
flowchart LR
  subgraph FE["dashboard/src - React 18 + TS + Vite"]
    M["main.tsx -> i18n -> App.tsx"]
    RT["routes/index.tsx - lazy pages"]
    PG["pages: Chat, Experts, Control, Agent, Settings, Admin"]
    AC["api/request.ts - Bearer JWT, X-Octop-Agent-Id"]
    WS["api/modules/wsChat.ts - WebSocket token"]
  end
  subgraph BLD["Vite build"]
    V["tsc -b and vite build"]
    OD["outDir = src/octop/dashboard"]
    SW["vite-plugin-pwa - autoUpdate"]
  end
  subgraph BE["Python wheel - one process"]
    SPA["bundled SPA at src/octop/dashboard"]
    FB["api/app.py spa_fallback"]
    API["/api/* JSON and WS chat endpoint"]
  end
  M --> RT
  RT --> PG
  PG --> AC
  PG --> WS
  M --> V
  V --> OD
  OD --> SW
  SW --> SPA
  SPA --> FB
  AC -->|HTTP /api| API
  WS -->|WebSocket| API
```

### 7.6 Source anchors / 源码锚点

| Figure | Verified source anchors |
|--------|-------------------------|
| 7.1 Layers | `src/octop/api/app.py:52`, `src/octop/infra/server.py:32`, `src/octop/cli/registry.py:6`, `dashboard/src/main.tsx` |
| 7.2 Startup | `src/octop/launch.py:18`, `src/octop/infra/server.py:61-150`, `src/octop/api/app.py:52` |
| 7.3 Message flow | `src/octop/api/routers/chat/ws.py:33`, `src/octop/infra/gateway/process/processor.py:79,229,390`, `src/octop/infra/agents/manager.py:414`, `src/octop/infra/gateway/threads.py:22`, `src/octop/infra/cron/job.py:68`, `src/octop/infra/gateway/gateway.py:319` |
| 7.4 Storage | `src/octop/infra/db/migrations/001_initial.sql`, `src/octop/infra/db/services.py:29`, `src/octop/api/common/agent.py:10` |
| 7.5 Frontend | `dashboard/src/main.tsx`, `dashboard/src/App.tsx`, `dashboard/src/routes/index.tsx`, `dashboard/src/api/request.ts`, `dashboard/vite.config.ts:50`, `src/octop/api/app.py:198-226` |

## See also

- [AGENTS.md](../AGENTS.md) — module boundaries, hard bans, change workflow
- [Architecture Decision Records](./adr/) — single-process, no queue (ADR 001)
- [Configuration](configuration.md) — `~/.octop/` layout + env vars
- [API reference](api.md) — every route, body, and error
- [CLI reference](cli.md) — every subcommand
- [Personas](personas.md) — MBTI templates and the mbti_profiles data module
- [ACP integration](acp.md) — in/out ACP server and runner tool
- [Agent interop](agent-interop-mailbox.md),
  [agent call](agent-call-agent.md),
  [agent delegation](agent-delegation.md)
- [Agent backend file I/O](agent-backend-file-io.md) — content file rules
