## 2026-06-11 — Initial Codebase Overview

### What This Is
Leaked source of **Anthropic's Claude Code CLI** (`@anthropic-ai/claude-code`), a terminal-based AI coding assistant. ~1,900 files, ~512K lines of TypeScript using **React + Ink** for terminal UI, **Bun** as runtime.

### High-Level Architecture
- **Pipeline**: User Input → CLI Parser → QueryEngine → LLM API → Tool Loop → Terminal UI
- **UI**: React 19 + Ink (React renderer for terminals) — fully reactive CLI with components/hooks
- **Entry**: `src/entrypoints/cli.tsx` → `src/main.tsx` (Commander.js + React/Ink)
- **Runtime**: Bun >=1.1.0, single-threaded event loop

### Top-Level Structure
| Path | Purpose |
|---|---|
| `src/` | Core CLI source (~512K lines TS) |
| `web/` | Companion Next.js browser app |
| `mcp-server/` | MCP server for source exploration |
| `docs/` | Architecture, tools, commands docs |
| `scripts/` | Build (esbuild bundler), dev, test |
| `prompts/` | AI agent prompt templates (17 topics) |
| `Skill.md` | Skill system documentation |

### Key Modules (src/)
| Module | Location | Role |
|---|---|---|
| **QueryEngine** | `src/QueryEngine.ts` (~46K lines) | Core LLM interaction: streaming, tool-call loop, thinking mode, retries |
| **Tool System** | `src/Tool.ts` (~29K lines) + `src/tools/` | ~43 tool implementations (file I/O, search, bash, MCP, LSP, sub-agents) |
| **Command System** | `src/commands.ts` (~25K lines) + `src/commands/` | ~100 slash commands in 3 types (PromptCommand, LocalCommand, LocalJSXCommand) |
| **UI Components** | `src/components/` (~144 files) | React/Ink terminal UI: messages, dialogs, diffs, markdown, settings |
| **Hooks** | `src/hooks/` (~85 files) | React hooks for permissions, IDE integration, input, sessions, plugins |
| **Services** | `src/services/` (~37 dirs) | API, MCP, OAuth, LSP, Analytics, Plugins, Compact, Memory, Voice, Rate limiting |
| **Bridge** | `src/bridge/` (32 files) | IDE integration (VS Code, JetBrains) via bidirectional protocol |
| **Coordinator** | `src/coordinator/` | Multi-agent orchestration (gated) |
| **Plugins** | `src/plugins/` | Built-in + third-party plugin system |
| **Skills** | `src/skills/` | Reusable workflows, bundled skills, MCP skill builders |
| **Schemas** | `src/schemas/` | Zod v4 config schemas (user, project, org settings) |

### Build System
- **Bundler**: esbuild via `scripts/build-bundle.ts` → `dist/cli.mjs` (single binary)
- **Feature flags**: `bun:bundle` imports with dead-code elimination
- **Dev mode**: `scripts/bun-plugin-shims.ts` intercepts `bun:bundle` imports

### Companion Components
- **Web**: Next.js 14 + React 18 + Tailwind + Radix UI + Zustand + SWR
- **MCP Server**: `@modelcontextprotocol/sdk` + Express, named `warrioraashuu-codemaster`
- **Docker**: Multi-stage Alpine image using `oven/bun:1-alpine`

### Key Config
- TypeScript: strict, ESNext, JSX react-jsx, bundler resolution
- Biome: 2-space tabs, single quotes, no semicolons, 100 char width
- Bun: preloads shim plugin for dev

## 2026-06-11 — queryLoop 主循环分析

### 入口：`queryLoop()` 异步生成器函数

[src/query.ts:241-251](src/query.ts#L241-L251) — `async function* queryLoop(params, consumedCommandUuids)`

返回 `AsyncGenerator<StreamEvent | Message | ..., Terminal>`。每个 `yield` 产出一个 UI 事件，最终 `return` 一个 `Terminal`（对话终止原因）。

### 状态管理

[L268-279](src/query.ts#L268-L279) — `State` 对象：跨迭代可变状态（messages, toolUseContext, turnCount, autoCompactTracking 等）。用 `state = { ... }` 整体替换而非逐字段赋值，约束 continue 站点数。

[L306](src/query.ts#L306) — `while (true)` 主循环入口。每次迭代 = 一个 turn。

[L308-321](src/query.ts#L308-L321) — 每次迭代顶部解构 `state`，让循环体内直接用裸名访问。

### 迭代流程（6 步）

#### 1. 准备消息 [L365-546]

- [L365](src/query.ts#L365): 从 messages 中截取 compact 边界之后的部分
- [L379-394](src/query.ts#L379-L394): **Tool result budget** — 截断过大的 tool_result 内容
- [L401-410](src/query.ts#L401-L410): **Snip** — 裁剪旧消息，释放 token
- [L413-426](src/query.ts#L413-L426): **Microcompact** — 缓存编辑级别的压缩
- [L440-447](src/query.ts#L440-L447): **Context collapse** — 折叠已归档的消息
- [L453-468](src/query.ts#L453-L468): **Autocompact** — 主动压缩。若触发则 yield compact 边界消息，替换 messagesForQuery
- [L504-515](src/query.ts#L504-L515): 记录 pre-compact 的 context window，用于 task_budget 追踪
- [L593-648](src/query.ts#L593-L648): **Blocking limit check** — 若超硬限制且 autocompact 关闭，直接返回 `blocking_limit`

#### 2. 调模型 [L650-997]

- [L654](src/query.ts#L654): 内层 `while (attemptWithFallback)` — fallback 模型重试循环
- [L659-708](src/query.ts#L659-L708): `deps.callModel(...)` — 流式调用 Claude API，`for await` 消费 SSE 事件
- [L708-863](src/query.ts#L708-L863): 流式循环体：
  - 遇到 streaming fallback → 清空 assistantMessages/toolUseBlocks，切换模型重试
  - backfill tool_use 的 observable input 字段
  - **Withhold 机制** [L799-822](src/query.ts#L799-L822)：对 prompt-too-long / max-tokens / media-size 错误先不 yield，等恢复逻辑处理
  - 正常消息直接 yield
  - 收集 assistant message 和 tool_use block
  - Streaming tool executor 已完成的结果立即 yield
- [L893-953](src/query.ts#L893-L953): 如果 API 抛出 `FallbackTriggeredError` → 切 fallback 模型，continue 重试
- [L955-997](src/query.ts#L955-L997): 其他异常 → 生成错误消息，yield missing tool_result，return

#### 3. 错误恢复 [L999-1358]

工具调用前的检查点（`needsFollowUp === false`，即模型没要求调工具）：

- [L1062-1117](src/query.ts#L1062-L1117): **Prompt-too-long 恢复**：
  - 先尝试 context collapse drain（保持细粒度上下文）
  - 失败则 fall through 到 reactive compact
- [L1119-1175](src/query.ts#L1119-L1175): **Reactive compact** — 完整压缩重试。若已尝试过则放弃，yield 原始错误并 return
- [L1188-1256](src/query.ts#L1188-L1256): **Max-output-tokens 恢复**：
  - 第一次：静默扩容到 64K tokens 重试（[L1199-1221](src/query.ts#L1199-L1221)）
  - 后续：注入 "continue from where you left off" 消息，最多 3 次
- [L1267-1306](src/query.ts#L1267-L1306): **Stop hooks** — 检查是否该终止。若 hook 返回 blocking error → 拼入 messages，continue
- [L1308-1355](src/query.ts#L1308-L1355): **Token budget** — 若预算未耗尽且持续产出价值 → 注入 nudge 消息，continue
- [L1357](src/query.ts#L1357): 以上都不触发 → `return { reason: 'completed' }`

#### 4. 执行工具 [L1360-1590]

- [L1366-1379](src/query.ts#L1366-L1379): 若有 streamingToolExecutor → `getRemainingResults()`；否则 `runTools(...)`
- [L1384-1408](src/query.ts#L1384-L1408): `for await (const update of toolUpdates)` — 逐个 yield tool_result，更新 toolUseContext
- [L1411-1482](src/query.ts#L1411-L1482): 异步启动 **tool use summary** 生成（Haiku 模型，不阻塞）
- [L1485-1516](src/query.ts#L1485-L1516): 若 tool 执行期间被 abort → cleanup + return
- [L1519-1521](src/query.ts#L1519-L1521): Hook 阻止继续 → return
- [L1547-1590](src/query.ts#L1547-L1590): **Attachment messages** — 注入队列中的命令/通知、文件变更等

#### 5. 收尾 [L1592-1712]

- [L1599-1614](src/query.ts#L1599-L1614): 消费 memory prefetch 结果
- [L1620-1628](src/query.ts#L1620-L1628): 注入 skill discovery 结果
- [L1632-1643](src/query.ts#L1632-L1643): 清理已消费的队列命令
- [L1660-1671](src/query.ts#L1660-L1671): 刷新 MCP tools
- [L1705-1712](src/query.ts#L1705-L1712): 检查 maxTurns 限制
- [L1715-1727](src/query.ts#L1715-L1727): 组装下一轮 state：`messages = [...旧, ...assistant, ...toolResults]`，`turnCount++`

#### 6. 继续 [L1727-1728]

`state = next` → 回到 while 顶部 → 下一 turn 开始

### 关键设计决策

| 决策 | 位置 | 原因 |
|---|---|---|
| AsyncGenerator 而非 callback | [L241](src/query.ts#L241) | 调用方逐个消费事件，内部保持同步写法的可读性 |
| State 整体替换 | [L268](src/query.ts#L268) | 约束 continue 站点数，避免逐个字段赋值遗漏 |
| Withhold → Recover 模式 | [L799-822](src/query.ts#L799-L822) | 错误先不展示给用户，等恢复逻辑跑完再决定 |
| Streaming tool execution | [L562-568](src/query.ts#L562-L568) | 工具在模型还在流式输出时就启动执行，减少延迟 |
| Autocompact 先于 API 调用 | [L453](src/query.ts#L453) | 确保发送前 token 数在限制内，避免 413 错误 |
| Fallback 模型循环 | [L654](src/query.ts#L654) | 模型过载时无缝切换，不丢上下文 |
| 多 continue 站点 | [L1115](src/query.ts#L1115), [L1165](src/query.ts#L1165), [L1220](src/query.ts#L1220), [L1250](src/query.ts#L1250), [L1304](src/query.ts#L1304), [L1340](src/query.ts#L1340) | 不同恢复路径都回到循环顶，共享同一套准备→调模型→执行流程 |

### 一句话总结

**调模型 → 有 tool 就执行 tool 然后拼接消息继续调，没 tool 就跑 stop hooks 结束。中间穿插 compaction、错误恢复、fallback 重试、token budget 检查。** 这就是 Claude Code 能在一次用户请求中多轮调用工具直到任务完成的引擎。

## 2026-06-11 — TombstoneMessage（墓碑消息）

### 定义

[src/types/message.ts:297-302](src/types/message.ts#L297-L302):

```typescript
interface TombstoneMessage {
  type: 'tombstone'
  originalType: 'assistant' | 'user' | 'system'
  uuid: UUID        // ← 要删掉的那条消息的 uuid
  timestamp: string
}
```

### 用途

**撤回已 yield 的消息。** 消费方匹配 `uuid`，找到对应消息，从 UI 和 transcript 中移除。

### 使用场景

[src/query.ts:712-718](src/query.ts#L712-L718): 模型 streaming 到一半触发 fallback（切备用模型），之前已 yield 的 assistant 消息变成孤儿——签名对新模型无效，原样发给 API 会 400。yield 一批 tombstone，UI 清掉旧消息，再重头 stream。

```
streaming 中 → fallback 触发 → yield tombstone(旧消息 uuid) → UI 删除旧消息 → 重新 stream
```

## 2026-06-11 — CCR 远程命令生命周期

### 背景

CCR (Claude Code Remote) 是手机 App / Web 端远程控制 CLI 的协议，跑在 `api.anthropic.com` 上。

### 消息流

```
📱 手机  ──→  CCR 服务器  ──SSE──→  CLI worker
           event_id: "evt_abc123"     enqueue({ uuid: "evt_abc123", mode: 'prompt' })
```

UUID 是 CCR 服务器生成的追踪 ID，CLI 只透传。

### 三种 delivery 状态

| 状态 | 触发点 | 含义 |
|------|--------|------|
| `received` | SSE 事件到达，[ccrClient.ts:444](src/cli/transports/ccrClient.ts#L444) | "CLI 收到了" |
| `processing` | 队列消费，queryLoop 处理，[query.ts:1639](src/query.ts#L1639) | "AI 开始处理" |
| `processed` | query() 正常结束，[query.ts:236](src/query.ts#L236) | "处理完成" |

### 实现

[src/utils/commandLifecycle.ts](src/utils/commandLifecycle.ts) — 全局单例 listener 模式：

```typescript
let listener: CommandLifecycleListener | null = null

export function notifyCommandLifecycle(uuid: string, state: 'started' | 'completed') {
  listener?.(uuid, state)  // → ccrClient.reportDelivery(uuid, 'processing' | 'processed')
}
```

### 入队路径

[src/cli/print.ts:3920-3928](src/cli/print.ts#L3920-L3928) — CCR 消息到达 → 提取 uuid → enqueue：

```typescript
onInboundMessage(msg) {
  const { content, uuid } = extractInboundMessageFields(msg)
  enqueue({ value: content, mode: 'prompt', uuid, skipSlashCommands: true })
}
```

### consumedCommandUuids 不对称通知

[src/query.ts:229-237](src/query.ts#L229-L237):

```
query() 创建空数组 → queryLoop push uuid + notify('started')
                                 ↓
                    queryLoop return 后:
                    for uuid in consumedCommandUuids:
                      notify('completed')     // 只在线程正常结束时触发
```

若 queryLoop 抛异常或被 `.return()` 终止，`yield*` 穿透，**不执行** completed 通知 → 命令只收到 `started` 没 `completed` → 上层检测到失败。

## 2026-06-11 — QueryDeps（依赖注入 / Port 边界）

### 定义

[src/query/deps.ts:21-31](src/query/deps.ts#L21-L31):

```typescript
type QueryDeps = {
  callModel: typeof queryModelWithStreaming  // 调 Claude API
  microcompact: typeof microcompactMessages  // 缓存编辑级压缩
  autocompact: typeof autoCompactIfNeeded    // 主动 token 压缩
  uuid: () => string                          // 生成 UUID
}
```

### 设计意图

**给 queryLoop 的编排逻辑和外部 I/O 世界之间划一条边界（port），避免 spyOn 样板代码。**

```
编排逻辑（纯决策）                I/O 世界（副作用）
──────────────                   ──────────────
"该调模型了"             →       callModel()      →  HTTP SSE
"该压缩了"               →       microcompact()   →  缓存编辑
"太长了，主动压"          →       autocompact()   →  调 compaction agent
"生成唯一 ID"            →       uuid()           →  crypto.randomUUID
```

### 为什么只有 4 个

注释 [deps.ts:19-20](src/query/deps.ts#L19-L20) 说明：这 4 个是最常被 mock 的函数（每个被 6-8 个测试文件 spyOn）。先验证模式，后续可能加 `runTools`、`handleStopHooks` 等。

### 为什么不用 spyOn

spyOn 是**事后劫持**模块系统（依赖 Bun/jest 的模块 mock 机制），DI 是**事前声明**接口（依赖类型契约）。前者每个测试文件都要 import 模块 + spyOn，DI 只需 `params.deps = fakeDeps`。

## 2026-06-11 — QueryEngine（Headless/SDK 会话管理器）

### 定位

[src/QueryEngine.ts:175-183](src/QueryEngine.ts#L175-L183):

> QueryEngine owns the query lifecycle and session state for a conversation. One QueryEngine per conversation. Each submitMessage() call starts a new turn.

**一句话：QueryEngine 是给 headless/SDK 用的 ask() 包装层，持有跨 turn 会话状态，产出 SDKMessage 流。**

### 会话状态

```typescript
class QueryEngine {
  mutableMessages: Message[]           // 消息历史，跨 turn 累积
  readFileState: FileStateCache        // 文件读取缓存
  permissionDenials: SDKPermissionDenial[]  // 权限拒绝
  totalUsage: NonNullableUsage         // 累计 token 用量
  discoveredSkillNames: Set<string>    // skill 发现追踪
}
```

### submitMessage() 流程

```
submitMessage(prompt)
  ├── 组装 system prompt / userContext / processUserInputContext
  ├── processUserInput() → 处理斜杠命令、注入附件
  ├── transcript 持久化
  ├── 调 query()（即 queryLoop）
  ├── 把 query() 产出的 Message 转成 SDKMessage yield 出去
  └── 更新 totalUsage / permissionDenials
```

### 调用链

[print.ts:2147](src/cli/print.ts#L2147) → `ask()` → `new QueryEngine()` → `engine.submitMessage()` → `query()` → `queryLoop()`

### 和 queryLoop 的上下层关系

```
QueryEngine（会话级）
  ├── 管：session 状态、系统提示词、transcript、用量、权限
  └── 调 ↓

queryLoop（turn 级）
  └── 管：compaction、调模型、执行工具、错误恢复、继续/终止
```

### 使用范围

**只被 headless/SDK 路径用**。REPL (TUI) 路径不走这里——REPL 有自己基于 React 的状态管理。

## 2026-06-11 — 两种运行模式：REPL vs Headless/SDK

| | REPL (TUI) | Headless / SDK |
|---|---|---|
| **入口** | `cli.tsx` → `main.tsx` | `--print` / SDK / CCR |
| **启动命令** | `claude`（交互式） | `claude -p "..."` / SDK 调用 |
| **UI** | React 19 + Ink 终端渲染 | 无 UI，只输出结构化数据 |
| **交互方式** | 用户坐在终端前逐轮对话 | 程序调用，一次提交一个 prompt |
| **输出格式** | React 组件树 → 终端字符 | `AsyncGenerator<SDKMessage>` |
| **状态管理** | AppState + React hooks | QueryEngine 实例 |
| **调 query()** | REPL 自己管理调用 | QueryEngine 代理调用 |

### 两条路径汇合点

```
REPL (TUI):  用户输入 → REPL → query() → queryLoop ─→ Ink 渲染
Headless:    程序调用 → ask() → QueryEngine → query() → queryLoop ─→ SDKMessage
```

`query()` / `queryLoop` 是共享核心。上层包装不同，下层编排相同。

## 2026-06-11 — Agent System Deep Dive

### 三种 Agent 类型的定位

代码中有三种「多 agent」能力，都在 `AgentTool.call()` 里分支：

| 类型 | 触发条件 | 特点 |
|---|---|---|
| **普通 Subagent** | 指定 `subagent_type` | 独立 prompt、受限工具集、隔离的 toolUseContext |
| **Fork Subagent** | `FORK_SUBAGENT` flag + 无 `subagent_type` | 继承父 agent 完整历史，所有 child 共享 prompt cache 前缀 |
| **Teammate (Swarm)** | 指定 `name` + `team_name` | 进程内/跨进程共存，通过 `SendMessageTool` 通信 |

### Fork Subagent 的核心技巧

`src/tools/AgentTool/forkSubagent.ts` — 给父 agent 的所有 tool_use 块塞入**虚假占位 tool_result**（"Fork started — processing in background"），使所有 fork child 的 API 请求前缀完全一致，最大化 server 端 prompt cache 命中。子 agent 看到的「历史」是父 agent 的完整对话，但所有工具执行结果都被替换成了占位文本。

### Sync Agent 的 2 秒后台化

`AgentTool.call()` — 同步 agent 跑超过 2 秒弹出 `<BackgroundHint />`，agent 被推进 `void` 闭包继续跑。此时 agent 的 tool 执行仍然在改文件——用户的新请求如果并发修改同一文件，可能出现竞争。

### Coordinator 的工具隔离

`src/coordinator/coordinatorMode.ts` — Coordinator 是特殊的 worker agent，可以从 worker 的工具列表里移除 `TeamCreate`/`TeamDelete`/`SendMessage`/`SyntheticOutput`，确保只有 coordinator 能组建团队。`AgentTool.call()` 在代码层面 guard：teammate 不能 spawn teammate。

## 2026-06-11 — Tool System Design

### Tool 接口定义

`src/Tool.ts` — Tool 是一个 **TypeScript 类型**（非 class），~40 个方法/属性，通过 `buildTool()` + `TOOL_DEFAULTS` 工厂函数创建：

```typescript
// Tool.ts:783
buildTool(def) → 将 def 与 TOOL_DEFAULTS 合并，fail-closed 默认值：
  isConcurrencySafe → false     isReadOnly → false
  checkPermissions → allow      isEnabled → true
```

### 工具注册

`src/tools.ts:193` `getAllBaseTools()` — 硬编码的巨型数组，所有内置工具显式 import 后列出。很多工具用 feature flag 做编译时 gating：`...(feature('KAIROS') ? [SleepTool] : [])`。

### 权限执行流

```
validateInput(args, context) → checkPermissions(args, context) → canUseTool(...forceDecision) → execute
  结构化校验       →      安全/策略决策         →     最终外部关卡（用户审批 + hook）
```

- `validateInput`: 返回 `{ result: true }` 或 `{ result: false, message, errorCode }` — 纯输入校验
- `checkPermissions`: 返回 `PermissionResult` (`allow | deny | ask`) — 工具自定义的安全逻辑
- `canUseTool`: 外部传入的函数 — 融合 deny/allow rules、auto mode 的 ML classifier、用户交互

### Streaming Tool Executor

`src/query.ts:562-568` — 模型还在流式输出时，tool 已经开始并行执行。`StreamingToolExecutor` 管理 tool 的 pending/in-progress/completed 状态，每完成一个立即 yield tool_result。若中途触发 fallback 切换模型，旧 executor 的 pending results 被 discard。

## 2026-06-11 — Plugin vs Skill 区分

### 本质差异

| | Plugin | Skill |
|---|---|---|
| **粒度** | 可分发功能包（bundles skills + agents + hooks + MCP + LSP） | 单个 prompt 模板 |
| **注册** | marketplace 安装 / 内置 | 自动从 `.claude/skills/` 目录发现 |
| **输出** | 多个 Component 对象 | `ContentBlockParam[]`（文本块注入） |
| **生命周期** | 安装 → enable/disable → 组件加载 | 启动时 load → 调用时 inject |

### Skill 的两种执行上下文

`context: 'inline'` — prompt 直接注入父 agent 当前对话
`context: 'fork'` — fork 出门 agent，在子 agent 里独立执行，避免污染父 agent 上下文

### 条件 Skill 激活

`src/skills/loadSkillsDir.ts` — skills 的 frontmatter 可声明 `paths`（gitignore 风格文件匹配规则）。当用户编辑文件时，`activateConditionalSkillsForPaths()` 自动匹配并激活对应 skill，无需用户手动调用。通过 `ignore` 库做 gitignore 风格的路径匹配。

## 2026-06-11 — 上下文压缩的三层策略

每次 API 调用前，按顺序依次运行：

| 层 | 位置 | 粒度 | 机制 |
|---|---|---|---|
| **Snip** | `query.ts:401` | 消息级（删旧消息） | 裁剪超出窗口的旧消息，释放 token |
| **Microcompact** | `query.ts:414` | 缓存编辑级 | 利用 API 的缓存删除能力，删除冗余 tool_result |
| **Autocompact** | `query.ts:454` | 对话级（摘要化） | 将历史压缩成摘要，保留最近消息 |

失败后的兜底：
| **ReactiveCompact** | `query.ts:1119` | 对话级 | 收到 413/prompt-too-long 后才触发，strip images + 完整压缩重试 |

顺序必须 SNIP 先：SNIP 删除最旧的消息 → Autocompact 看到的是已经过裁剪的消息，摘要范围更精准。

## 2026-06-11 — Feature Flag 体系

### 编译时 vs 运行时

`bun:bundle` 的 `feature('XXX')` 是**编译时 dead code elimination**：esbuild 在 bundle 阶段决定是否包含代码。`GrowthBook` (`services/analytics/growthbook.ts`) 是**运行时 A/B 实验**：代码始终在包里，根据用户哈希决定走哪条分支。

### 关键约束

`feature()` 只能用在 `if` / 三元表达式条件位置——因为 esbuild 的 tree-shaking 依赖条件判断。提取到变量（`const enabled = feature('XXX')`）会导致 esbuild 无法分析控制流，dead code 不会被消除。

### 常见 flag 示例

`CACHED_MICROCOMPACT`, `HISTORY_SNIP`, `CONTEXT_COLLAPSE`, `REACTIVE_COMPACT`, `TOKEN_BUDGET`, `KAIROS`, `BUDDY`, `FORK_SUBAGENT`, `COORDINATOR_MODE`, `CHICAGO_MCP`

## 2026-06-11 — QueryEngine 的分阶段迁移

`src/QueryEngine.ts:176-179` 的注释揭示了设计意图：

> can be used by both the headless/SDK path and **(in a future phase) the REPL**

当前状态：
- **Phase 1（已完成）**：从 `ask()` 提取出 `QueryEngine` 类，给 headless/SDK 路径用
- **Phase 2（未完成）**：改造 QueryEngine 支持 React 状态外部注入，让 REPL 也用它

两者的状态管理模型差异是主要障碍：QueryEngine 用 `this.mutableMessages`（class 可变字段），REPL 用 React hooks + AppState（不可变 + reactivity cycle）。合并需要一个桥接层让类内部的修改能触发 React re-render。

## 2026-06-11 — Prompt 约束 vs 代码约束

Claude Code 同时使用两种约束方式：

- **代码约束**（确定性）：`isConcurrencySafe()`、`checkPermissions()`、`allowedTools`、deny rules、`AgentTool` spawn guard
- **Prompt 约束**（建议性）：system prompt 里的行为规范、skill frontmatter 的 prompt 文本

选择原则：
- **安全问题 / 不可逆操作** → 必须代码约束（模型不可靠，prompt 只是建议）
- **行为偏好 / 风格指导** → prompt 约束即可（不需要确定性）
- **坐标型问题**（如 teammate 不能 spawn teammate = 防止递归爆炸）→ 代码约束

但过度依赖代码约束也有代价：每次加规则要改代码、测试、发版。prompt 约束可以直接改配置文件或 skill frontmatter，迭代快得多。

## 2026-06-11 — tool_use 完整生命周期

### 概览：一个 tool_use 从生到死

```
模型输出 tool_use block
  → StreamingToolExecutor 流式拾取
  → 并发/串行调度
  → runToolUse() 校验 → 权限 → hook → call()
  → tool.call() 实际执行
  → 后处理（hook、截断）
  → yield tool_result 回 queryLoop
  → yield 到 UI / SDK consumer
```

### 阶段 0：模型产生 tool_use

[src/query.ts:659-708](src/query.ts#L659-L708) — `deps.callModel()` 返回 `AsyncGenerator`，流式产出 SSE 事件。每个 `content_block_start` / `content_block_delta` 累积成完整的 `ToolUseBlock`：

```typescript
interface ToolUseBlock {
  id: string          // toolu_01abc...
  name: string        // 'Read' | 'Bash' | 'Agent' | ...
  input: object       // { file_path: '/src/foo.ts' } | { command: 'npm test' } | ...
}
```

### 阶段 1：queryLoop 接到 tool_use

[src/query.ts:826-862](src/query.ts#L826-L862) — 流式循环体里，每个 `assistant` 消息被解析：

```typescript
if (message.type === 'assistant') {
  assistantMessages.push(message)
  const toolUseBlocks = message.content.filter(c => c.type === 'tool_use')
  if (toolUseBlocks.length > 0) {
    toolUseBlocks.push(...toolUseBlocks)
    needsFollowUp = true              // ← 有 tool → 这轮还没完
  }
  // 有 StreamingToolExecutor → 立刻开始流式执行
  if (streamingToolExecutor && !aborted) {
    for (const toolBlock of toolUseBlocks) {
      streamingToolExecutor.addTool(toolBlock, message)
    }
  }
  // 已完成的结果立即 yield
  for (const result of streamingToolExecutor.getCompletedResults()) {
    yield result.message
  }
}
```

### 阶段 2：StreamingToolExecutor 流式调度

[src/services/tools/StreamingToolExecutor.ts](src/services/tools/StreamingToolExecutor.ts) — 在模型还在输出后续 block 时，已完成的 tool_use 就开始执行。

**状态机**：`queued → executing → completed → yielded`

```typescript
addTool(block, assistantMessage) {
  // 1. 找 tool 定义
  const toolDef = findToolByName(tools, block.name)
  // 2. 判断是否并发安全
  const isConcurrencySafe = toolDef.isConcurrencySafe(parsedInput)
  // 3. 入队
  this.tools.push({ id, block, status: 'queued', isConcurrencySafe })
  // 4. 触发调度
  void this.processQueue()
}
```

**并发控制** [L129-135](src/services/tools/StreamingToolExecutor.ts#L129-L135)：

```typescript
canExecuteTool(isConcurrencySafe: boolean): boolean {
  const executing = this.tools.filter(t => t.status === 'executing')
  return executing.length === 0  // 没人在跑 → 可以
    || (isConcurrencySafe && executing.every(t => t.isConcurrencySafe))
    // 自己在并发安全 + 正在跑的都是并发安全 → 可以
}
```

按到达顺序启动，但**结果按完成顺序 yield**。并发安全的 tool 可以同时跑，不安全 tool 必须等前面的都完成。

**错误级联** [L354-363](src/services/tools/StreamingToolExecutor.ts#L354-L363)：Bash tool 出错会 `siblingAbortController.abort('sibling_error')` → 其他还在跑的 tool 收到 abort 信号 → 生成人工 error message 替代正常 tool_result。

### 阶段 3：runToolUse() — 完整的执行包装

[src/services/tools/toolExecution.ts:337](src/services/tools/toolExecution.ts#L337) — `async function* runToolUse()`，在 `tool.call()` 外面包了多层：

```
runToolUse(toolBlock, assistantMessage, canUseTool, toolUseContext)
  │
  ├─ 1. inputSchema.parse(input)          → 校验输入格式
  ├─ 2. checkPermissions(input, context)  → 权限决策
  ├─ 3. executePreToolUseHooks()          → hook 可在 call 前修改 input
  ├─ 4. checkPermissionsAndCallTool()     → 最终权限确认 + 调 call()
  │       │
  │       └─ tool.call(callInput, toolUseContext, canUseTool, assistantMessage, onProgress)
  │            ↑
  │            你的 BriefTool.call() / AgentTool.call() / ReadTool.call()
  │
  ├─ 5. executePostToolUseHooks()         → call 后的 hook
  ├─ 6. truncateToolResult()              → 截断超大结果
  └─ 7. yield { message, contextModifier }
```

### 阶段 4：checkPermissionsAndCallTool — 权限 + 实际执行

[toolExecution.ts:599-1222](src/services/tools/toolExecution.ts#L599-L1222)：

```typescript
async function checkPermissionsAndCallTool(tool, toolUseID, input, ...) {
  // 1. 权限检查
  const permissionDecision = await canUseTool(tool.name, input, ...)
  if (permissionDecision.behavior === 'deny') → 返回 REJECT_MESSAGE
  if (permissionDecision.updatedInput) → input = updatedInput

  // 2. 调工具
  const result = await tool.call(
    callInput,
    toolUseContext,
    canUseTool,
    assistantMessage,
    progress => onToolProgress(progress)  // 进度回调
  )

  // 3. 记录耗时、返回
  return { result, durationMs }
}
```

### 阶段 5：结果回 queryLoop

[src/query.ts:1380-1408](src/query.ts#L1380-L1408) — streaming 完成后，queryLoop 执行剩余工具：

```typescript
// streamingToolExecutor 还有没跑完的 → getRemainingResults()
// 没有 streamingToolExecutor → runTools() 批量执行
const toolUpdates = streamingToolExecutor
  ? streamingToolExecutor.getRemainingResults()
  : runTools(toolUseBlocks, assistantMessages, canUseTool, toolUseContext)

for await (const update of toolUpdates) {
  if (update.message) {
    yield update.message        // tool_result 给 UI
    toolResults.push(...)       // 收集供下次 API 调用
  }
  if (update.newContext) {
    toolUseContext = { ...update.newContext, queryTracking }
  }
}
```

### 阶段 6：拼入下一轮 messages

[src/query.ts:1715-1717](src/query.ts#L1715-L1717)：

```typescript
const next: State = {
  messages: [...messagesForQuery, ...assistantMessages, ...toolResults],
  //             旧消息           模型这轮的回复      工具执行结果
  //             ↓                ↓                   ↓
  //             user: "帮我..."   assistant:          user: tool_result
  //                              [text, tool_use]     "file content..."
}
```

### 两条执行路径对比

| | StreamingToolExecutor 路径 | runTools() 路径 |
|---|---|---|
| **时机** | 模型 streaming 期间 | streaming 完成后 |
| **并发** | 按到达顺序，有就执行 | 按 `partitionToolCalls()` 分区，批量并发 |
| **配置要求** | `config.gates.streamingToolExecution` 为 true | 始终可用 |
| **优势** | 工具执行被 streaming 延迟覆盖 | 更可控，支持 contextModifier 串行链 |
| **同一 turn 能共存吗** | 能——streaming 期间完成的已经被 yield 了，没完成的由 `getRemainingResults()` 继续 |

### 关键设计要点

| 设计 | 位置 | 作用 |
|------|------|------|
| tool_use block 一完整就执行 | [query.ts:841-843](src/query.ts#L841-L843) | Streaming 延迟覆盖工具执行延迟 |
| 按到达顺序 yield，不按完成顺序 | [StreamingToolExecutor.ts:417-439](src/services/tools/StreamingToolExecutor.ts#L417-L439) | 保证 API 的 tool_result 顺序和 tool_use 顺序一致 |
| Bash 出错 abort 兄弟 tool | [StreamingToolExecutor.ts:358-363](src/services/tools/StreamingToolExecutor.ts#L358-L363) | 只 Bash 错误触发级联，Read/WebFetch 错误不触发 |
| 流式 fallback 清空 executor | [query.ts:733-741](src/query.ts#L733-L741) | 切模型后旧 tool 结果作废，tombstone 旧消息 |
| 并发安全读工具才并行 | [toolOrchestration.ts:91-116](src/services/tools/toolOrchestration.ts#L91-L116) | 只读工具（Read/Grep/Glob）并发，写工具（Edit/Write/Bash）串行 |
| runToolUse 包装 call | [toolExecution.ts:337](src/services/tools/toolExecution.ts#L337) | 校验 → 权限 → hook → call → hook → truncate，统一的执行管道 |

## 2026-06-11 — 推荐阅读顺序（10 个核心文件）

按理解 Claude Code 架构的优先级排列：

| # | 文件 | 理由 |
|---|------|------|
| 1 | [src/query.ts](src/query.ts) | **心脏**。queryLoop 主循环——compaction、调模型、执行工具、错误恢复、继续/终止。看懂这个，整条链路就通了 |
| 2 | [src/Tool.ts](src/Tool.ts) | **工具宪法**。`Tool<T>` 接口定义、`buildTool()` 泛型工厂。所有工具都从这里来 |
| 3 | [src/tools/AgentTool/AgentTool.tsx](src/tools/AgentTool/AgentTool.tsx) | **最复杂的工具**。子 agent 派发：选 agent、同步/异步决策、worktree 隔离、后台化。1400 行旗舰 |
| 4 | [src/services/tools/toolExecution.ts](src/services/tools/toolExecution.ts) | **工具执行引擎**。`runToolUse()` → 校验 → 权限 → hook → `tool.call()` → 后处理。工具生命周期的完整实现 |
| 5 | [src/services/tools/toolOrchestration.ts](src/services/tools/toolOrchestration.ts) | **并发编排**。读写分区、串行/并发调度。小而精，~190 行 |
| 6 | [src/QueryEngine.ts](src/QueryEngine.ts) | **会话壳**。headless/SDK 入口：system prompt 组装、transcript 持久化、SDKMessage 格式化 |
| 7 | [src/utils/systemPrompt.ts](src/utils/systemPrompt.ts) | **身份组装**。system prompt 的分支——coordinator mode、agent 定义、append prompt——全在这里拼 |
| 8 | [src/services/api/claude.ts](src/services/api/claude.ts) | **API 对话层**。`queryModelWithStreaming()`——SSE 流式解析、thinking block 处理、tool_use 回填 |
| 9 | [src/tools/AgentTool/runAgent.ts](src/tools/AgentTool/runAgent.ts) | **子 agent 的 queryLoop**。子 agent 内部也是一个 query 循环——调 query()、注入 agent 专属行为 |
| 10 | [src/services/compact/autoCompact.ts](src/services/compact/autoCompact.ts) | **压缩决策**。什么时候 compact、怎么生成摘要、怎么拼接 boundary message |

### 阅读顺序

```
1. Tool.ts              → 先懂"工具是什么"
4. toolExecution.ts     → 再看"工具怎么跑"
5. toolOrchestration.ts → 接着"工具怎么调度"
8. claude.ts            → 然后"模型怎么调"
2. query.ts             → 现在能看懂主循环了
3. AgentTool.tsx        → 最复杂的工具
9. runAgent.ts          → 子 agent 的内部循环
7. systemPrompt.ts      → 模型的"人设"怎么拼
6. QueryEngine.ts       → 外层会话壳
10. autoCompact.ts      → 上下文管理
```

前 5 个读完，就理解了"模型决定用工具 → 工具执行完 → 结果返回模型"的完整链路。加上 query.ts 和 AgentTool，覆盖 80% 核心逻辑。

## 2026-06-11 — Tool.ts 深度解读（工具系统的宪法）

### 解决的核心问题

Claude Code 有四十多种工具——读文件、写文件、跑 bash、搜代码、派子 agent、调 MCP 服务器——长得完全不同。Read 需要 `file_path`，Bash 需要 `command`，Edit 需要 `file_path` + `old_string` + `new_string`。如果每个工具的接口不同，`runToolUse()` 就得写四十多个 if-else。

**Tool.ts 让所有工具"看起来一样"。** 它是所有工具的宪法：定接口、定默认值、定类型传播。

### 三大泛型参数

[Tool.ts:362-366](src/Tool.ts#L362-L366)：

```typescript
type Tool<Input, Output, Progress> = { ... }
```

- `Input`：工具输入的 Zod schema 类型。Read → `{ file_path: string }`，Bash → `{ command: string }`，Agent → `{ prompt, subagent_type?, ... }`
- `Output`：返回值类型。Agent → `{ status: 'completed', content: [...] }`，Bash → `{ stdout, stderr, ... }`
- `Progress`：进度事件类型。Bash → `bash_progress`（逐行输出），Agent → `agent_progress`（工具调用完成）

同一个接口，三个参数不同，四十多种工具共享同一个形状。

### 接口的四类方法（~50 个）

**执行类** — 工具怎么跑：

| 方法 | 作用 |
|------|------|
| `call(args, ctx, canUseTool, msg, onProgress)` | **核心**。实际执行逻辑 |
| `validateInput(args, ctx)` | 纯数据校验（ReadTool 在这里检查文件是否存在） |
| `checkPermissions(args, ctx)` | 权限判断（AgentTool 在 auto 模式下返回 `passthrough`） |
| `backfillObservableInput(input)` | 在 observable 看到前补全 legacy 字段 |

**元数据类** — 描述自己：

| 方法 | 作用 |
|------|------|
| `name`, `aliases`, `searchHint` | 标识和关键词匹配 |
| `inputSchema` (Zod) | 模型产生的 tool_use 参数校验 |
| `description(input, opts)` | 动态工具描述（模型看到的） |
| `prompt(opts)` | 额外 prompt 注入 system prompt（AgentTool 列所有可用 agent） |
| `userFacingName(input)`, `userFacingNameBackgroundColor(input)` | UI 显示名和颜色 |

**调度类** — 影响并发/中断决策：

| 方法 | 默认值 | 作用 |
|------|--------|------|
| `isConcurrencySafe(input)` | `false` | 能否并行？Read true，Bash false |
| `isReadOnly(input)` | `false` | 只读？影响 `partitionToolCalls` 分区 |
| `isDestructive(input)` | `false` | 不可逆？触发警告 |
| `interruptBehavior()` | `'block'` | 用户 ESC 时取消还是继续 |
| `shouldDefer` / `alwaysLoad` | — | 延迟/立即加载 schema |

**渲染类** — UI 怎么画：

| 方法 | 渲染时机 |
|------|----------|
| `renderToolUseMessage` | 工具被调用时 |
| `renderToolResultMessage` | 工具执行完后 |
| `renderToolUseProgressMessage` | 执行中的进度 |
| `renderToolUseRejectedMessage` | 权限被拒 |
| `renderToolUseErrorMessage` | 执行出错 |
| `renderGroupedToolUse` | 多个同类工具合并（如 5 个 Grep） |
| `getToolUseSummary` | 压缩视图 |
| `getActivityDescription` | Spinner 旁文字 |
| `mapToolResultToToolResultBlockParam` | call() 返回值 → API 格式的 tool_result block |
| `extractSearchText` | Transcript 搜索文本提取 |

### ToolUseContext：工具被调时的全部上下文

[Tool.ts:158-300](src/Tool.ts#L158-L300) — ~140 行的巨型对象。工具不是孤立跑的，需要知道：

- `options.tools` — 父 agent 的工具池（AgentTool 用这个给子 agent 分配工具）
- `options.mainLoopModel` — 当前模型
- `options.agentDefinitions` — 可用 agent 类型
- `abortController` — 用户 ESC 用的
- `readFileState` — 文件读取缓存（LRU）
- `getAppState()` / `setAppState(fn)` — 读写全局状态
- `messages` — 完整对话历史
- `queryTracking` — 链式追踪（主 → 子 → 子子 agent）
- `renderedSystemPrompt` — 父渲染后的 system prompt 字节（fork 缓存复用）
- `contentReplacementState` — tool result 预算截断
- `setInProgressToolUseIDs` — 标记正在执行的 tool
- `setResponseLength` — 更新 token 统计
- `toolDecisions` — 权限决策记录

### buildTool() 与默认值模式

[Tool.ts:783-792](src/Tool.ts#L783-L792) — 所有工具定义都经过这一个函数：

```typescript
function buildTool<D extends AnyToolDef>(def: D): BuiltTool<D> {
  return { ...TOOL_DEFAULTS, userFacingName: () => def.name, ...def }
}
```

缺的字段由 `TOOL_DEFAULTS` [L757-769](src/Tool.ts#L757-L769) 补满：

| 方法 | 默认值 | 倾向 |
|------|--------|------|
| `isEnabled` | `() => true` | 可用 |
| `isConcurrencySafe` | `() => false` | **fail-closed**：宁可串行慢一点，不可错误并发 |
| `isReadOnly` | `() => false` | **fail-closed**：宁可假设会写，不可假设只读 |
| `isDestructive` | `() => false` | 保守 |
| `checkPermissions` | `() => ({ behavior: 'allow', updatedInput })` | 信任权限系统 |
| `toAutoClassifierInput` | `() => ''` | 跳过分类器（security-relevant 工具必须覆写） |
| `userFacingName` | `() => def.name` | 用工具名 |

**默认值全部偏向安全。** 工具作者忘了声明 `isConcurrencySafe: true`，最坏后果是工具被串行执行（慢了），而不是错误并发导致数据损坏。

### 最精妙的设计：`buildTool<D>` 泛型保留 literal types

[Tool.ts:735-741](src/Tool.ts#L735-L741) — `BuiltTool<D>` 类型级 spread：

```typescript
type BuiltTool<D> = Omit<D, DefaultableToolKeys> & {
  [K in DefaultableToolKeys]-?:
    K extends keyof D
      ? undefined extends D[K] ? ToolDefaults[K] : D[K]
      : ToolDefaults[K]
}
```

效果：TS 从传入的对象字面量**自动推断** `D` 的精确类型。`name` 是字面量 `'Agent'` 而非 `string`，`call` 的参数类型是精确的 `AgentToolInput` 而非 `any`。从定义点到所有调用点，类型无损。

**为什么用 `satisfies` 而非 `as`**：`satisfies` 校验但不加宽——保留原对象的字面量细节。`as` 会强制上转型，丢失所有精确信息。

### 工具查找

[Tool.ts:348-359](src/Tool.ts#L348-L359)：

```typescript
toolMatchesName(tool, name)     // name 或 alias 任一匹配
findToolByName(tools, name)     // 在工具数组里线性查找
```

Agent 的 `aliases: ['Task']` 让旧 API 调用（用 `Task` 而非 `Agent`）仍能找到这个工具。

### 一句话总结

**Tool.ts 做三件事：定接口（五十多种工具统一形状）、定默认值（安全优先，fail-closed）、定类型流（`buildTool<D>` 泛型让每个工具的精确类型从定义点无损传播到所有调用点）。** 新工程师加工具只需 `buildTool({ name, call, inputSchema })`——三个字段，一个函数。这就是好接口设计的定义。
