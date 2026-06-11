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
