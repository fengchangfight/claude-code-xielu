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

## 2026-06-11 — AgentTool.tsx 白话解读

### 做什么

**让 Claude 能派另一个 Claude 去干活。** 它是 `buildTool({ name: 'Agent' })` 的 1400 行实现——Claude Code 里最长、最复杂的工具文件。

### 调用入口三段分流

[AgentTool.tsx:284-316](src/tools/AgentTool/AgentTool.tsx#L284-L316)：

```
AgentTool.call()
├── teamName && name → spawnTeammate()  (swarm: tmux/in-process 队友)
├── 缺 subagent_type + fork gate 开 → fork 路径 (继承父全部上下文)
└── 有 subagent_type → 普通 agent 路径 (独立身份 + 独立工具池)
```

### 三条路径的 system prompt 来源

| 路径 | system prompt 来源 | 缓存 |
|------|-------------------|------|
| Fork | `toolUseContext.renderedSystemPrompt`（父的渲染后字节） | **命中**——字节级相同 |
| 普通 agent | `selectedAgent.getSystemPrompt()` + `enhanceSystemPromptWithEnvDetails()` | 冷启动——独立生成 |
| Swarm | 无——不在同一对话里 | 无 |

### 选 Agent 的四步检查

[AgentTool.tsx:337-430](src/tools/AgentTool/AgentTool.tsx#L337-L430)：

1. `allowedAgentTypes` 过滤（父 Agent 写了 `Agent(Explore, Plan)` → 只能这两类）
2. `filterDeniedAgents()` —— deny rules 过滤（组织策略说禁止某类 agent）
3. 按 `agentType` 查找
4. `hasRequiredMcpServers()` —— MCP 依赖检查（声明了需要 github MCP 但没连上 → 抛错，最多等 30 秒）

## 2026-06-11 — 工具调用错误处理

### 核心哲学

**错误不崩溃，而是变成消息。** 不管工具怎么出错——权限拒绝、文件不存在、bash 命令失败、网络超时——全部都包装成 `is_error: true` 的 tool_result 喂回模型。模型自己判断是重试、换方法、还是告诉用户。这和传统软件的 try/catch 做分支判断不同——把错误当作另一种消息交给模型的自然语言推理去处理。

### 5 层错误处理

#### 第 1 层：工具不存在

[toolExecution.ts:369-410](src/services/tools/toolExecution.ts#L369-L410) — 模型幻觉了一个不存在的工具名：

```typescript
if (!tool) {
  yield { message: { content: `<tool_use_error>Error: No such tool available: ${toolName}</tool_use_error>`, is_error: true } }
  return
}
```

模型看到错误 → 知道自己记错了工具名 → 换一个。不炸到上层。

#### 第 2 层：输入校验失败（validateInput）

[toolExecution.ts:683-723](src/services/tools/toolExecution.ts#L683-L723) — `tool.validateInput()` 返回 `{ result: false, message, errorCode }`：

```
ReadTool:  { file_path: "nonexistent.ts" } → validateInput → { result: false, message: "File not found" }
EditTool:  { old_string: "abc" }           → validateInput → { result: false, message: "old_string not found in file" }
```

**不浪费 API 去执行一个注定失败的操作。** 在 `tool.call()` 之前就拦住了。

#### 第 3 层：权限拒绝

[toolExecution.ts](src/services/tools/toolExecution.ts) — `checkPermissions()` 返回 `behavior: 'deny'` → 返回 `REJECT_MESSAGE`（"用户拒绝了这个操作"）→ `is_error: true`。模型看到后不再重试同一个调用，改策略。

#### 第 4 层：tool.call() 内抛异常

[toolExecution.ts:1620-1745](src/services/tools/toolExecution.ts#L1620-L1745) — 最主要的错误处理：

```typescript
try {
  const result = await tool.call(callInput, ...)
} catch (error) {
  // 1. 分类错误
  const content = formatError(error)
  const isInterrupt = error instanceof AbortError

  // 2. 跑 PostToolUseFailure hooks
  for await (const hookResult of runPostToolUseFailureHooks(...)) { ... }

  // 3. 生成 error tool_result — 不 throw，转成消息
  yield { message: { content: [{ type: 'tool_result', content, is_error: true, tool_use_id }] } }
}
```

**关键**：异常不 throw 到上层打断 queryLoop。全部转成 `is_error: true` 的 tool_result → 下一轮模型看到错误 → 自己决定（重试？换方案？报告用户？）。

**错误分类** [toolExecution.ts:150-171](src/services/tools/toolExecution.ts#L150-L171)：

| 错误类型 | 给模型看的内容 | 给分析看的内容 |
|----------|--------------|--------------|
| `TelemetrySafeError` | 安全摘要 | 完整 telemetry message |
| Node.js 文件错误（ENOENT/EACCES） | 原始错误码 | error code string |
| `ShellError` | shell 输出（标准输出 + 标准错误） | 构造器名（不被 minify） |
| `AbortError` | "User interrupted" | reason tag |
| 其他 `Error` | 构造器名 | 构造器名 |
| 非 Error（string/number） | "UnknownError" | "UnknownError" |

#### 第 4.5 层：StreamingToolExecutor 的级联终止

[StreamingToolExecutor.ts:354-363](src/services/tools/StreamingToolExecutor.ts#L354-L363) — 并发场景特有：

```
Tool A (Bash: npm install): 执行中 → 出错！
  ↓
siblingAbortController.abort('sibling_error')
  ↓
Tool B (Bash: npm test):   在队列 → abort → synthetic error: "Cancelled: Bash(npm install) errored"
Tool C (Read):             在队列 → abort → synthetic error
Tool D (Grep):             已完成 → 不受影响
Tool E (Write):            还没开始 → 被跳过
```

**只有 Bash 错误才触发级联**——Read/WebFetch 错误不触发。因为一个文件读失败不影响另一个文件的搜索，但 bash 命令有隐式依赖链（mkdir 失败 → 后续命令可能无意义）。

```typescript
if (isErrorResult) {
  thisToolErrored = true
  if (tool.block.name === BASH_TOOL_NAME) {   // ← 只有 Bash 触发级联
    this.hasErrored = true
    this.siblingAbortController.abort('sibling_error')
  }
}
```

#### 第 5 层：queryLoop 的兜底

[query.ts:955-997](src/query.ts#L955-L997) — 如果 `runTools` 本身抛异常（不是单个 tool 出错，而是整个工具执行链崩溃）：

```typescript
} catch (error) {
  yield* yieldMissingToolResultBlocks(assistantMessages, errorMessage)
  yield createAssistantAPIErrorMessage({ content: errorMessage })
  return { reason: 'model_error', error }
}
```

补发缺失的 tool_result（API 下次调用需要每个 tool_use 都有对应的 tool_result），发 assistant 错误消息，然后退出 turn。

### 完整流程

```
模型调 Tool("Read", { file_path: "nonexistent.ts" })
  ↓
runToolUse()
  ├─ 工具不存在？              → <tool_use_error: No such tool>
  ├─ abort 信号？               → CANCEL_MESSAGE
  ├─ validateInput 失败？       → <tool_use_error: File not found>
  ├─ checkPermissions deny？    → REJECT_MESSAGE
  ├─ StreamingToolExecutor abort？→ synthetic error message
  ├─ tool.call() 抛异常？       → catch → formatError → PostToolUseFailure hooks
  │                              → <tool_result is_error=true>
  └─ 成功                      → <tool_result is_error=false>
  ↓
流回 queryLoop → 拼入 messages → 下一轮模型看到 <tool_result is_error=true>
  ↓
模型决策："文件不存在，让我先 ls 看看有什么文件"
```

### 关键设计要点

| 设计 | 效果 |
|------|------|
| 异常转消息不转 throw | 错误在 turn 内消化，不会炸到 session 级 |
| validateInput 在 call 之前 | 提前拦截可预判的错误，省 API 调用 |
| Bash 级联但 Read 不级联 | 精确控制终止半径——该断的断，不该断的继续 |
| PostToolUseFailure hooks | hook 可以在错误时注入修复建议或额外上下文 |
| queryLoop 兜底补 missing tool_result | API 不报"tool_use has no tool_result"错误 |

### 同步/异步的 6 条件裁决

[AgentTool.tsx:567](src/tools/AgentTool/AgentTool.tsx#L567)：

```
shouldRunAsync = (
  run_in_background           // 模型要求后台
  || selectedAgent.background // agent 定义标记
  || isCoordinator            // 工头不等工人
  || isForkSubagentEnabled()  // fork 统一异步模型
  || assistantForceAsync      // assistant 不能阻塞用户
  || isProactiveActive()      // proactive 系统在跑
) && !isBackgroundTasksDisabled
```

### 异步路径：射后不管

[AgentTool.tsx:695-764](src/tools/AgentTool/AgentTool.tsx#L695-L764) — ~70 行：

```
registerAsyncAgent() → void runAgent() → 立即返回 { status: 'async_launched', agentId, outputFile }
```

agent 完成后 → `enqueueAgentNotification()` → `<task-notification>` 注入主对话队列。Abort controller 和父不绑定——用户 ESC 不影响后台 agent。

### 同步路径：微型 queryLoop 消费器

[AgentTool.tsx:783-1200](src/tools/AgentTool/AgentTool.tsx#L783-L1200) — 代码里最复杂的一段：

```
runAgent() → for await (message)
  ├── >2s 无输出 → BackgroundHint（"跑太久了，切后台？"）
  ├── 用户切后台 → iterator.return() + 重新 runAgent(isAsync:true)
  ├── ESC → throw AbortError
  ├── 异常 → extractPartialResult（尽可能返回已有消息）
  └── done → finalizeAgentTool()
```

最精妙的部分是**同步中途切异步** [L901-1044](src/tools/AgentTool/AgentTool.tsx#L901-L1044)：跑了一半的 iterator 被 `.return()` 优雅终止（释放 MCP 连接），保留已收集的 `agentMessages`，用完全相同的 `runAgentParams` 重新启动（只改 `isAsync: true`），同步 call 立刻返回 `async_launched`。共享参数，零重复。

## 2026-06-11 — Agent 执行模型

### 不是线程，不是进程，不是传统协程

每个 Agent 实例是**一个 `async generator`**（`queryLoop`），在 Bun 单线程事件循环上运行。多个 agent "并发" = 多个 async generator 在同一个事件循环里通过 `await` 交错推进。

```
Bun 单线程事件循环
┌─────────────────────────────────────────┐
│ 主 agent: await callModel() → 释放       │
│ 子 agent A: await callModel() → 释放     │
│ 子 agent B: await tool.call() → 释放     │
│ 子 agent C: await bash() → 释放          │
│                                         │
│ 全是 I/O 等待，谁等到谁推进               │
└─────────────────────────────────────────┘
```

### 和 Python asyncio 本质相同

| Python asyncio | JavaScript | 作用 |
|---------------|------------|------|
| `asyncio.create_task()` | `void asyncFunc()` | 启动独立任务 |
| `asyncio.gather()` | `Promise.all()` | 并发等待 |
| `asyncio.wait(FIRST_COMPLETED)` | `Promise.race()` | 等第一个完成 |
| `async for` | `for await...of` | 消费异步迭代 |
| 事件循环 `await` 出让 | 事件循环 `await` 出让 | 协作式调度 |

唯一区别：JavaScript 没有 `asyncio.run()`——事件循环由宿主环境自带。

### 同步 vs 异步 agent 的区别

| | 同步 | 异步 |
|---|---|---|
| 主 agent | `await` 等到子 agent 跑完 | 不 wait，立刻返回 |
| 子 agent | 同一调用栈内执行 | `void` 启动，事件循环独立推进 |
| 适用 | 快速只读 agent（Explore、Plan） | 长 duration agent |

## 2026-06-11 — agentDefinitions 基础设施

### 是什么

**"有哪些 agent 可用"的完整注册表**。六大来源，按优先级覆盖：

```
builtInAgents        最低优先级（6 个内置）
  ↓ 覆盖
pluginAgents          插件提供的
  ↓ 覆盖
userSettings          ~/.claude/agents/*.md
  ↓ 覆盖
projectSettings       .claude/agents/*.md
  ↓ 覆盖
flagSettings          GrowthBook 下发
  ↓ 覆盖
managedAgents         最高优先级（组织策略）
```

[loadAgentsDir.ts:193-221](src/tools/AgentTool/loadAgentsDir.ts#L193-L221) — `getActiveAgentsFromList()`：同名 `agentType` 后面的覆盖前面的。

### Agent 定义结构

[loadAgentsDir.ts:106-166](src/tools/AgentTool/loadAgentsDir.ts#L106-L166) — `AgentDefinition` 是三种子类型的 union：

```typescript
BuiltInAgentDefinition   → source: 'built-in',   getSystemPrompt({ toolUseContext })
CustomAgentDefinition    → source: 'userSettings' | 'projectSettings' | ...
PluginAgentDefinition    → source: 'plugin',      plugin: string
```

关键 20 个字段：`agentType`、`tools`、`disallowedTools`、`model`、`permissionMode`、`skills`、`mcpServers`、`background`、`isolation`、`maxTurns`、`color`、`memory`、`hooks`、`omitClaudeMd` 等。

### 自定义 Agent

用户写 `.claude/agents/my-agent.md`：

```markdown
---
name: my-code-reviewer
description: Security-focused code reviewer
tools: Read, Grep, Bash
model: sonnet
---
You are a security reviewer...
```

系统自动扫描 → `parseAgentFromMarkdown()` → Zoe schema 校验 → `CustomAgentDefinition`。

### Agent 的本质

**Agent = 一段 system prompt + 一套允许的工具，放进一个独立的 queryLoop 里跑到终止。**

LLM 不能创建新 agent 类型。它只能从注册表里选模板，写 prompt。AgentTool.call() 拿模板 + prompt → 产出一个运行中的实例（一个 async generator）。

## 2026-06-11 — Fork vs 普通 Agent 决策

| | Fork | 普通 Agent |
|---|---|---|
| **子 agent 角色** | 和父一样 | 和父不同 |
| **system prompt** | 继承父的渲染后字节 | 独立生成 |
| **工具池** | `useExactTools: true`，父的原始数组 | `assembleToolPool()`，独立组装 |
| **首请求缓存** | 命中（字节级相同） | 冷启动 |
| **需要父上下文吗** | 需要 | 不需要 |
| **典型场景** | "继续刚才的工作" | "帮我去搜一下代码" |

**为什么不是一直 fork**：fork 灌给子 agent 满脑子父的上下文。如果子任务是完全不同的领域（"帮我写下周团建邮件" vs 父在修核电站代码），无关上下文会干扰，3 个 turn 的绕路比缓存的 5 秒贵。

## 2026-06-11 — Worktree 隔离

### 为什么需要

**防止并发 agent 互相踩脚。** 三个 worker 同时跑，都在同一目录：

```
Worker A: Write(src/login.ts, "重写")      Worker B: Read(src/login.ts) ← 读到什么？
Worker A: git commit -m "重构"              Worker B: git commit -m "测试" ← commit 了啥？
Worker C: npm install                       Worker A: npm test ← 依赖被改了
```

文件系统竞态 + Git 状态混乱 + 构建产物冲突。

### 怎么解决

`git worktree add .claude/worktrees/agent-xxx/ feature-branch`——创建完整的工作目录副本，共享 `.git`，各自工作在独立分支。Agent 结束 → 无改动自动删，有改动保留。

### 代价

创建 worktree 需要 `createAgentWorktree()` ~200-500ms。不是所有 agent 都开——toolOrchestration 保证串行写工具不冲突，大部分同步 agent 在主目录安全运行。

## 2026-06-11 — 同步 Agent 的好处 vs 异步的延迟

### 同步 agent 比异步多什么

| | 同步 | 异步 |
|---|---|---|
| 结果可用时机 | **同一轮**继续处理 | 下 N 轮才看到 |
| API 往返 | 省 1 轮（结果 inline） | 多 1 轮（等通知 + 消费） |
| 上下文 | 连续，结果直接拼入 assistantMessages | 断裂——通知和前面的决策隔了 round |
| 模型可做的事 | 看到结果后同一轮立刻修正 | 下一轮重新理解后修正 |

```typescript
// 同步：单轮多步
模型: "查一下 auth" → Agent(Explore, prompt) → 结果: "validate.ts:42" → "我来修" → Edit(...)

// 异步：多轮
模型: "查一下 auth" → Agent(Explore, prompt, run_in_background: true) → "我启动了 agent"
// --- 第 N 轮 ---
<task-notification: validate.ts:42...>
模型: "找到了，我来修" → Edit(...)
```

### 为什么不全用同步

同步阻塞主线程——agent 跑 60 秒，用户 60 秒内按 ESC 无响应。Coordinator 下同步等价于"一个个等"——破坏并发协调。

### 异步结果不一定是下一轮

**可能是第 2 轮、第 N 轮，取决于主模型当前多忙。**

机制 [query.ts:1568-1643](src/query.ts#L1568-L1643)：

```
Agent 完成 → enqueueAgentNotification() → 入队 priority: 'later'
  ↓
queryLoop 每轮 drain 队列
  ├── 有 Sleep 工具?  → drain 'later' → ✅ 收到通知
  ├── 无 Sleep + 有 tool 调用? → 只 drain 'next' → ❌ 跳过 'later'
  └── 用户输入 prompt? → drain 'next' + 'later' → ✅ 收到通知
```

**Sleep 工具是关键**——模型通过调 Sleep 告诉系统"我在等，清一下后台消息"。

| 场景 | 延迟 |
|------|------|
| 主模型调了 Sleep | 下一轮（"正好在等"） |
| 主模型密集调工具 5 轮 | 可能第 5-6 轮（"忙完才看"） |
| 5 个 agent 同时完成 | 下一轮一次性收 5 条通知（"批处理"） |

## 2026-06-11 — 工具一定是 Agent 调用的吗

**是。** 工具没有独立于 agent 的生命周期——所有工具的 `call()` 都在某个 agent 的 queryLoop 里执行。但**谁决定调用**分两种：

```
工具调用的决策方：

├── 模型决定（99%+）
│    模型产出 tool_use → runToolUse → tool.call()
│    "agent 自己决定怎么干活"
│
└── 系统决定（<1%）
     ├── 附件解析 [attachments.ts:2104](src/utils/attachments.ts#L2104) → FileReadTool.call()
     ├── MCP server 代理 [entrypoints/mcp.ts:150](src/entrypoints/mcp.ts#L150) → 任意 tool
     └── 这些也在 queryLoop 里，走完整的 runToolUse → checkPermissionsAndCallTool
         决策不是模型做的，但执行载体还是 agent
```

两者都走 `runToolUse()` → 权限 + hook 检查。区别只在**谁决定**——模型或系统代码。

## 2026-06-11 — Agent 工具系统的通用设计问题

设计一个 agent 的 tooling 模块通常需要解决 11 个维度的问题。以下以 Claude Code 的设计为例逐一对照。

### 1. 工具定义与发现

**问题**：模型怎么知道有哪些工具？描述写太长吃 token，太短挑错。

**Claude Code 做法**：`Tool<T>` 接口统一形状，`buildTool()` 注册，`description()` 动态生成，`prompt()` 注入额外上下文。`searchHint` 支持关键词匹配。`shouldDefer`/`alwaysLoad` 控制 schema 延迟。

### 2. 输入校验

**问题**：模型的 tool_use 参数可能不合法。太严 → 不灵活，太松 → 浪费 API。

**Claude Code 做法**：两层校验。`inputSchema.parse()`（Zod 格式） + `validateInput()`（语义校验）。失败 → 提前生成 `is_error: true`，**不浪费 API 去执行**。

### 3. 权限与安全

**问题**：烦人的权限确认 vs 安全漏洞。auto 模式需要平衡。

**Claude Code 做法**：`checkPermissions()` → `canUseTool()` → deny/allow rules + auto mode 分类器 + 用户交互。多来源规则按 priority 覆盖。`isDestructive()` 标记不可逆操作。

### 4. 执行调度

**问题**：多个 tool_use 串行还是并行？怎么决策？

**Claude Code 做法**：`partitionToolCalls()` 按 `isConcurrencySafe()` 分区——只读并发，写入串行。`StreamingToolExecutor` 在 streaming 期间就开始执行。

### 5. 上下文注入

**问题**：工具需要哪些信息？太小不足，太大耦合。

**Claude Code 做法**：`ToolUseContext` 140 行巨型对象——工具池、abortController、文件缓存、对话历史、链式追踪、renderedSystemPrompt。所有工具的 `call()` 从这里拿。

### 6. 错误处理

**问题**：工具出错怎么办？抛异常 vs 返回错误消息？

**Claude Code 做法**：**异常转消息。** 5 层处理——不存在 → validateInput → checkPermissions → call() → 级联终止。`is_error: true` 的 tool_result 喂回模型。Bash 错误才级联，Read 不级联。

### 7. 结果格式化

**问题**：工具输出怎么变成模型能理解的文本？截断多少？

**Claude Code 做法**：`mapToolResultToToolResultBlockParam()` 统一转换。`maxResultSizeChars` 截断。超大结果持久化到磁盘。`ONE_SHOT_BUILTIN_AGENT_TYPES` 省略 `<usage>`。

### 8. 进度反馈

**问题**：长任务怎么让用户知道"在跑，不是卡了"？

**Claude Code 做法**：`ToolProgress<P>` 泛型——每个工具有自己的进度类型。`onProgress()` 回调。>2 秒无输出显示 BackgroundHint。

### 9. 隔离与副作用

**问题**：并发 agent 怎么不被互相干扰？

**Claude Code 做法**：`isConcurrencySafe()` 声明 + partition 分区 + git worktree 按需创建。Agent 结束自动清理。

### 10. 可扩展性

**问题**：加新工具的门槛？第三方怎么提供工具？

**Claude Code 做法**：`buildTool()` 统一入口——`name` + `call` + `inputSchema` + 7 个默认值。MCP 工具自动桥接。Plugin 注册。自定义 agent 通过 markdown frontmatter。

### 11. 可观测性

**问题**：出问题怎么排查？哪个 tool 在哪步出错？

**Claude Code 做法**：`logEvent('tengu_tool_use_*')` 系列事件。`classifyToolError()` 分类。`toolDecisions` Map 记录权限来源。`queryTracking` 追踪 agent 调用链。OTel 集成。工具参数脱敏。

### 总结表

| 问题域 | 核心冲突 | Claude Code 的解决 |
|--------|----------|-------------------|
| 定义与发现 | 描述越长越准 vs 越省 token | `description()` 动态生成 + `searchHint` |
| 输入校验 | 太严不灵活 vs 太松浪费 | Zod + `validateInput()` 两层 |
| 权限安全 | 太频繁烦人 vs 太稀疏危险 | deny/allow rules + auto 分类器 |
| 执行调度 | 并发快 vs 安全串行 | `isConcurrencySafe()` 声明式分区 |
| 上下文注入 | 太小不足 vs 太大耦合 | `ToolUseContext` 统一 |
| 错误处理 | 太激进误杀 vs 太宽松浪费 | 异常转消息 + Bash 才级联 |
| 结果格式化 | 太长吃 token vs 太短缺信息 | 截断 + 持久化 + 特殊 case 省略 |
| 进度反馈 | 太频繁风暴 vs 太稀疏"卡了" | 2 秒阈值 + 类型化 progress |
| 隔离管理 | 太重慢 vs 太轻乱 | worktree 按需 + 自动清理 |
| 可扩展性 | 太复杂吓人 vs 太简单不够 | `buildTool()` 默认值补全 |
| 可观测性 | 太多贵 vs 太少没法排查 | 分事件 + 脱敏 + OTel |

## 2026-06-11 — 普通工具 vs MCP 工具

### 六个核心差异

| | 普通工具 | MCP 工具 |
|---|---|---|
| **定义方式** | `buildTool()` TypeScript 代码 | MCP server JSON + `{ ...MCPTool }` spread |
| **Schema** | Zod (`inputSchema`) | JSON Schema (`inputJSONSchema`) |
| **call()** | 本地代码逻辑 | RPC 远程调用 (`client.callTool()`) |
| **权限** | 可自己判断 `allow`/`deny`/`passthrough` | 永远 `passthrough`（auto 分类器决定） |
| **并发安全** | 基于 input 动态判断 | 依赖服务器 `readOnlyHint`/`destructiveHint`（静态） |
| **描述** | 可控，不需截断 | 需截断到 `MAX_MCP_DESCRIPTION_LENGTH` |

### 注册方式不同

[client.ts:1767-1832](src/services/mcp/client.ts#L1767-L1832) — MCP 工具不是 `buildTool()` 创建的，而是 `{ ...MCPTool, /* override */ }`。`MCPTool` 是预定义的半成品模板，每个具体 MCP 工具只覆盖差异字段：

```typescript
return {
  ...MCPTool,                          // 通用模板（call/description/checkPermissions 等）
  name: fullyQualifiedName,
  mcpInfo: { serverName, toolName },
  isMcp: true,
  inputJSONSchema: tool.inputSchema,  // 不转 Zod
}
```

### call() 是代理

MCP 工具的 `call()` 不是执行本地代码，而是**发 MCP 协议请求给远程服务器**，把响应翻译成 `ToolResult` 格式。普通工具的 `call()` 直接调文件系统/网络/子进程。

### 工具池组装

[assembleToolPool](src/tools.ts#L345-L367) — 拼装顺序故意把 built-in 排在前面、MCP 排在后面：

```typescript
return uniqBy(
  [...builtInTools].sort(byName).concat(allowedMcpTools.sort(byName)),
  'name',
)
```

`uniqBy` 保留第一次出现——built-in 同名优先。排序保证 prompt cache 稳定（built-in 是连续前缀，MCP 后置不会打断 cache 的 key 序列）。

## 2026-06-11 — Abort Controller 三层次级联

### 让工具中断的三层树

```
toolUseContext.abortController (root)     ← 用户 ESC → 整个 turn 终止
  │ createChildAbortController()
  ↓
siblingAbortController (StreamingToolExecutor) ← Bash 错误 → 杀兄弟，不杀父
  │ createChildAbortController()
  ↓
toolAbortController (单个 tool)           ← 权限拒绝 / Bash 子进程监听
```

### 每层的终止半径

| 层 | 谁触发 | 终止什么 | 不终止什么 |
|----|--------|---------|-----------|
| root | 用户 ESC / 新消息 | 整个 turn | 异步子 agent |
| sibling | Bash 错误 | 正在跑的兄弟 tool | root（queryLoop 继续） |
| per-tool | 权限拒绝 / 子进程 signal | 单个 tool | 兄弟 tool |

### 向上冒泡的逻辑

[StreamingToolExecutor.ts:304-317](src/services/tools/StreamingToolExecutor.ts#L304-L317)：

```typescript
toolAbortController.signal.addEventListener('abort', () => {
  if (
    toolAbortController.signal.reason !== 'sibling_error' &&   // ← 不冒泡
    !this.toolUseContext.abortController.signal.aborted
  ) {
    this.toolUseContext.abortController.abort(                 // ← 冒泡到 root
      toolAbortController.signal.reason
    )
  }
}, { once: true })
```

**`sibling_error` 不冒泡**——Bash 错误只杀兄弟，不回头杀父。**权限拒绝冒泡**——用户明确禁了，应该终止整个 turn。

### "杀"子 agent 的本质

不是 OS 层面的 `kill`。是三个 JavaScript 操作：

```typescript
// 1. 改 task 记录
task.status = 'killed'
// 2. 发 abort signal
abortController.abort('user_request')
// 3. 子 agent 下次 await 醒来 → 自检 signal.aborted → 清理 → return
```

子 agent 在等 `await callModel()` 时不会被中断——必须等当前 API 请求完成，下一个检查点才能看到 abort。但 agent 从不死循环（都是 `await` I/O），所以一定会在下一个 `await` 点响应。

## 2026-06-11 — StreamingToolExecutor 的依赖处理

### 问题

模型可能在一轮里输出多个有依赖关系的 tool_use：

```typescript
// 模型在一个 assistant message 里同时输出：
Write(file.ts, "new content")   // isConcurrencySafe: false
Read(file.ts)                    // isConcurrencySafe: true
```

Read 需要看到 Write 的结果。如果并发执行，Read 可能读到旧内容。

### 解决方案：隐式依赖满足，不需要声明

靠两个保证：

**执行保证** — `canExecuteTool()` [L129-135](src/services/tools/StreamingToolExecutor.ts#L129-L135)：

```typescript
canExecuteTool(isConcurrencySafe): boolean {
  const executing = this.tools.filter(t => t.status === 'executing')
  return executing.length === 0
    || (isConcurrencySafe && executing.every(t => t.isConcurrencySafe))
}
```

**输出保证** — `getCompletedResults()` [L412-439](src/services/tools/StreamingToolExecutor.ts#L412-L439)：结果按到达顺序 yield，不按完成顺序。即使工具 B 比 A 先完成，B 也要等 A yield 后再产出。

### 流程示例

```
工具 1 (Write) 到达 → 没人跑 → 立即执行
工具 2 (Read)  到达 → Write 在跑 + unsafe → canExecute? NO → queued
工具 3 (Write) 到达 → Write 在跑 + unsafe → canExecute? NO → 自己 unsafe → break

工具 1 完成 → processQueue() 重新扫描
  工具 2 (Read)  → 没人跑了 → 立即执行
  工具 3 (Write) → Read 在跑 + safe + 自己 unsafe → break

工具 2 完成 → processQueue()
  工具 3 (Write) → 没人跑 → 执行

结果 yield 顺序: 1, 2, 3（始终和模型产出的顺序一致）
```

### 关键设计

`processQueue()` 在每次 `executeTool().promise.finally` 中重新触发 [L402-404](src/services/tools/StreamingToolExecutor.ts#L402-L404)。这意味着只要有一个工具完成了，队列就重新扫描——不会因工具完成而阻塞后面的工具。

## 2026-06-11 — toolExecution.ts 白话解读（工具执行的统一管道）

### 做什么

1746 行。所有工具的**统一执行管道**。不是某个工具的实现——是每一个工具从 API 到执行结果中间经过的那道门。

模型说 `Read(file_path="foo.ts")`。字符串到了 queryLoop，需要变成 `FileReadTool.call()` 的执行结果。但中间经过：找工具定义 → Zod 校验 → validateInput 语义校验 → checkPermissions 权限 → preToolUse hooks → call() → postToolUse hooks → 截断 → formatError。四十多种工具不能每个都自己写一遍这些。toolExecution.ts 把所有步骤装进一个管道——**工具作者只写 `call()`，其余的全在这。**

### 三大核心函数

```
runToolUse()                                     [L337] — 入口大门
  └── streamedCheckPermissionsAndCallTool()      [L492] — 进度桥
        └── checkPermissionsAndCallTool()        [L599] — 管道核心(~1150行)
              ├── inputSchema.safeParse()        → 第1关：Zod格式
              ├── tool.validateInput()           → 第2关：语义
              ├── canUseTool()                   → 第3关：权限
              ├── executePreToolUseHooks()       → 第4关：hook改input
              ├── backfillObservableInput        → 补全字段
              ├── tool.call()                    → 第5关：执行
              ├── executePostToolUseHooks()      → 第6关：hook改结果
              └── truncateToolResult()           → 第7关：截断
```

### runToolUse — 入口大门

[L337-490](src/services/tools/toolExecution.ts#L337-L490)。async generator。先找工具定义——两层查找：

1. `findToolByName(currentTools, toolName)` — 当前可见工具（受 deny rules 过滤）
2. `findToolByName(allBaseTools, toolName)` — alias fallback（老 transcript 用 `Task` 而非 `Agent`）

找到工具后，先查 abort signal，然后调 `streamedCheckPermissionsAndCallTool`。

### streamedCheckPermissionsAndCallTool — 进度桥

[L492-570](src/services/tools/toolExecution.ts#L492-L570)。**把 Promise 的结果转成 async iterable**。`checkPermissionsAndCallTool` 是 Promise-based（一次性返回 results[]），但 `runToolUse` 是 generator——需要在 call() 执行过程中逐条 yield progress。

解决方案：手动 `Stream` —— `checkPermissionsAndCallTool` 的 `onToolProgress` 回调 → `stream.enqueue(progress)`；完成 → `stream.enqueue(results[])`；闭流 → `stream.done()`。`runToolUse` 的 `for await (const update of stream)` 在 progress 到来时立刻 yield。

### checkPermissionsAndCallTool — 管道核心

[L599-1745](src/services/tools/toolExecution.ts#L599-L1745)（~1150 行，占文件 2/3）。6 步层层递进：

**第 1 关：Zod 格式校验** [L614-680] — `inputSchema.safeParse(input)`。格式不通过 → `<tool_use_error>InputValidationError: ...`。精妙点：deferred tool 没有被发送过 schema → `buildSchemaNotSentHint()` 拼接 "this tool's schema was not sent" → 模型知道要调 ToolSearch 补发。

**第 2 关：validateInput 语义校验** [L683-723] — 格式对了，但内容合法吗？ReadTool 检查文件是否存在，EditTool 检查 old_string 是否在文件里。比 Zod 高一层——语义而非语法。提前失败省 API。

**第 3 关：权限确认** [L850-1132] — `canUseTool(tool.name, input)`。不是简单的 allow/deny——内部有 auto 分类器、用户对话框、deny rules、hook 回调。精妙点：**递归重试**。Deny hooks 可能返回 `retry: true` → `checkPermissionsAndCallTool` 重新执行整个管道（不是重试 call()，是重试包括权限检查在内的完整流程）。

**第 4 关：backfill + hook 修改** [L1181-1205] — `backfillObservableInput` 补全 observers 看到但 model 原文缺的字段。关键：call() 拿到的是 model 的原始 file_path（保持 transcript 哈希稳定），不是 backfill 后的路径。

```typescript
if (backfilledClone && backfilledClone.file_path === processedInput.file_path) {
  // 恢复 model 的原始 file_path
  callInput = { ...processedInput, file_path: callInput.file_path }
}
```

**第 5 关：tool.call()** [L1206-1222] — 实际执行。`call()` 收到 ToolUseContext 精确副本 + `toolUseId` + `userModified` + `onProgress` 回调。

**第 6 关：后处理** — `executePostToolUseHooks` → `truncateToolResult`（超大结果持久化到磁盘）→ 返回最终 results[]。

### 异常处理：统一捕获

[L1620-1745] — 整个 try 包裹 `call()`。异常被 catch → `formatError()` 生成给模型看的文本 → `classifyToolError()` 生成给 telemetry 看的分类 → `PostToolUseFailure` hooks → 返回 `is_error: true` 的 tool_result。**异常不逃逸到 queryLoop。**

### 精妙之处

1. **双重校验（Zod + validateInput）**——格式错误 Zod 拦截，语义错误 validateInput 提前发现。不浪费 API。

2. **backfill 保持 transcript/VCR 哈希稳定**——模型原文保留，backfill 只在 observers 侧生效。

3. **progress 和 result 合并到一个 async iterable**——`streamedCheckPermissionsAndCallTool` 让 generator 逐条 yield progress 和 result，不需要两套回调。

4. **递归权限重试**——deny hooks 返回 `retry: true` → 重新执行完整管道，不跳过权限检查。

5. **错误分类双轨**——`formatError`（给模型看）和 `classifyToolError`（给分析看）分离。模型拿到有用的错误文本，分析系统拿到可聚合的分类。

**写入工具卡住队列，保证了依赖顺序；只读工具可并发，避免了无谓等待。**

## 2026-06-16 — 省 Token 机制全景

本次对话深入分析了整个代码库中所有服务于"省 token"的机制，共 30 个，分十大类。

### 一、对话压缩 (5 个)

| 机制 | 文件:行 | 做法 |
|------|---------|------|
| 完整压缩 | `compact.ts:387` — `compactConversation()` | LLM 将全历史压缩成 3-5K token 摘要 |
| 部分压缩 | `compact.ts:772` — `partialCompactConversation()` | 只压缩一半，另一半保留原文 |
| 自动压缩 | `autoCompact.ts:241` — `autoCompactIfNeeded()` | 窗口满前 13K token 主动触发 |
| SM 压缩 | `sessionMemoryCompact.ts:514` | 复用后台预提取的笔记，省一次 LLM 调用 |
| 反应压缩 | `query.ts:1118-1166` | 413 错误后才触发，平时不浪费 |

压缩中的子策略：
- `compact.ts:145` — 压缩前剥离图片/文档块，换 `[image]` 占位符
- `compact.ts:122-130` — 恢复文件/skill 附件时有严格 token 预算（总量 50K，单文件 5K，单 skill 5K）
- `compact.ts:1666` — `truncateToTokens()` 硬截断恢复内容

### 二、工具结果裁切 (4 个)

| 机制 | 文件:行 | 做法 |
|------|---------|------|
| 单工具持久化 | `toolResultStorage.ts:272` — `maybePersistLargeToolResult()` | 超 100K token 写磁盘，对话只留文件路径 |
| 同轮聚合预算 | `toolResultStorage.ts:924` — `applyToolResultBudget()` | 并行结果总量超 200K 字符时落地 |
| MCP 截断 | `mcpValidation.ts:200` — `truncateMcpContentIfNeeded()` | MCP 输出 25K token 截断 |
| 缓存一致性 | `toolResultStorage.ts:390` — `ContentReplacementState` | 确保对相同结果做相同替换决策→前缀字节一致→cache hit |

### 三、缓存编辑 / Microcompact (3 个)

| 机制 | 文件:行 | 做法 |
|------|---------|------|
| 缓存编辑删除 | `microCompact.ts:305` + `claude.ts:3127-3163` | `cache_edits` API 在 KV 缓存中直接删除旧 tool_result，不破坏前缀 |
| 时间触发清理 | `microCompact.ts:446` — `maybeTimeBasedMicrocompact()` | 距上次调用 >60min 清掉无用结果（缓存已过期） |
| API 端清理 | `apiMicrocompact.ts:64` — `getAPIContextManagement()` | 180K 输入时触发服务端 `clear_tool_uses`/`clear_thinking` |

### 四、Prompt 缓存 (4 个)

| 机制 | `claude.ts:行` | 做法 |
|------|---------------|------|
| cache_control 标记 | `:3063` — `addCacheBreakpoints()` | 每请求精确 1 个标记，Ant/订阅用户 1h TTL |
| cache_reference 复用 | `:3164-3202` | 已缓存 tool_result 加 reference 直接从 KV 读 |
| 1h TTL | `:393` — `should1hCacheTTL()` | Ant/订阅用户 1h，普通 5min |
| Sticky beta latch | `:1408-1456` | 动态 beta header 一旦发送就锁住，防缓存作废 |

### 五、Fork 缓存共享 (3 个)

| 机制 | 文件:行 | 做法 |
|------|---------|------|
| 虚假占位 tool_result | `forkSubagent.ts:91-155` — `buildForkedMessages()` | 所有 fork child 注入相同占位文本，保证前缀字节一致→cache 共享 |
| 复用父 system prompt | `forkSubagent.ts:54-58` | 传已渲染字节，避免 GrowthBook 冷热差异导致缓存失效 |
| 压缩 agent cache 共享 | `compact.ts:1136-1229` | 压缩 agent 复用主对话的前缀（同 system/tools/model），省 40-70K |

### 六、输出管控 (3 个)

| 机制 | 文件:行 | 做法 |
|------|---------|------|
| 默认 8K 上限 | `claude.ts:3394` + `context.ts:24` — `CAPPED_DEFAULT_MAX_TOKENS` | 压到 8K，只有 ~1% 请求重试到 64K |
| Token budget 续命 | `query/tokenBudget.ts:45` — `checkTokenBudget()` | 花到 90% 自动 nudge 继续，3 次 <500 token 停止 |
| 压缩输出限制 | `context.ts:12` — `COMPACT_MAX_OUTPUT_TOKENS=20K` | 压缩 API 输出限制 |

### 七、延迟工具加载 (1 个)

| 机制 | 文件:行 | 做法 |
|------|---------|------|
| 按需发送 schema | `claude.ts:1120-1172` — `isDeferredTool()` | 只发送已发现的工具 schema，未发现的用 `tool_reference` 存根 |

### 八、消息裁剪 (4 个)

| 机制 | 文件:行 | 做法 |
|------|---------|------|
| History Snip | `query.ts:396-410` | 裁剪超出窗口的旧消息 |
| Context Collapse | `query.ts:440-447` | 折叠已归档消息为摘要 |
| 媒体剥离 | `claude.ts:956` — `stripExcessMediaItems()` | 超 100 个从最旧开始删 |
| 字段剥离 | `claude.ts:1283-1296` | 无工具搜索时剥离 `tool_reference`、`caller`、`advisor`、签名块 |

### 九、文件去重 (1 个)

| 机制 | 位置 | 做法 |
|------|------|------|
| 未变化短桩 | `FileReadTool/prompt.ts` — `FILE_UNCHANGED_STUB` | 文件未变返回短桩而非完整内容 |

### 十、缓存监控 (1 个)

| 机制 | 文件:行 | 做法 |
|------|---------|------|
| 两阶段检测 | `promptCacheBreakDetection.ts:247/437` | 请求前哈希匹配 + 请求后 token 对比，>5% & >2K 才报警 |

### 关键洞察

**Prompt Cache 是最大头**——一次 hit 省 50-70K token。Fork Subagent 的字节级前缀共享是其中最精妙的设计。
**压缩/截断/延迟加载是辅助手段**，在缓存无法覆盖时兜底。
**ContentReplacementState** 贯穿压缩和工具结果裁切两层——确保相同输入产生相同替换决策，是缓存命中的前提条件。
