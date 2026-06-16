# Interview Questions for Claude Code Codebase

Generated 2026-06-11 from architecture review session.

---

## Part 1: Architecture & Module Design

### 1.1 QueryEngine vs queryLoop 的模块边界

Claude Code 的核心 pipeline `QueryEngine.ts`（类）和 `query.ts`（函数式循环）是两块最大的文件。`QueryEngine.submitMessage()` 里做了大量 query 前的准备工作（system prompt、skill discovery、permission wrapping），而 `queryLoop` 里又自己做了一遍 microcompact、autocompact、stop hooks。

**问题**：你觉得这两个模块当前的职责划分是否合理？如果你来设计，QueryEngine 应该「管到哪一步为止」？为什么？

> **答**：当前划分合理。QueryEngine 管"会话级"——system prompt 组装、斜杠命令处理、transcript 持久化、用量追踪、SDKMessage 格式化。queryLoop 管"turn 级"——compaction、调模型、跑工具、错误恢复、继续/终止。边界是 `query()` 调用。
>
> QueryEngine 应该止于"把 prompt 变成一次 query() 调用"。理由是：compaction 的时机决策（snip → microcompact → autocompact 的阶梯升压）需要看到每轮迭代后的最新 token 计数，放在 queryLoop 里自然。如果把 compaction 提到 QueryEngine，每次调 query() 前要做一轮 token 估算，但 queryLoop 内部的 tool_result 是动态产生的，QueryEngine 看不到。所以当前设计对——QueryEngine 做"进入循环前的准备"，queryLoop 做"循环内的自适应"。

### 1.2 deps 的边界标准

`src/query/deps.ts` 只有 4 个依赖（callModel, microcompact, autocompact, uuid），注释说"先验证模式"。如果要加第 5 个（比如 `runTools`），什么决定了该放进 deps vs 直接 import？边界是什么？

> **答**：标准是**是否需要在测试中被替换**。deps 是测试 seam——只有被 6-8 个测试文件 spyOn 过的函数才值得放进 deps。`runTools` 如果要进 deps，需要满足：(1) 多个测试文件需要 mock 它，(2) mock 的替代实现需要不同的行为（不只是 `vi.fn()` 计数）。如果只是偶尔 spyOn，直接 import + `vi.spyOn()` 就够了。另一个边界标准：放进 deps 的是**外部 I/O 操作**（网络、文件、加密随机），而纯计算/编排逻辑不应放——`runTools` 处于灰区，它内部又调了 `runToolUse` → `tool.call()`，mock `runTools` 意味着跳过整个工具执行链，适用场景有限。

### 1.3 为什么 REPL 不走 QueryEngine？

QueryEngine（headless/SDK 路径）和 REPL 路径都在调 `query()`，但上层状态管理完全不同——一个是 class + 可变字段，一个是 React hooks + AppState。设计者为什么要维护两条路而不是让 REPL 也走 QueryEngine？

> **答**：核心原因是输出格式不同。QueryEngine 产出 `AsyncGenerator<SDKMessage>`——标准化结构化消息流。REPL 需要的是 React 组件树 → Ink 渲染到终端。如果 REPL 走 QueryEngine，需要在 `SDKMessage` 之上再包一层 React 渲染适配，反而多一层转换。
>
> 还有状态管理不兼容：QueryEngine 持有 `mutableMessages`、`readFileState`、`totalUsage` 的内部副本——这些在 headless 场景下是事实来源。REPL 中这些状态在 AppState（React context）里，是 UI 组件树的共有状态。让 QueryEngine 和 AppState 保持双向同步会增加复杂度。两条路径在上层分叉、在 query() 汇合，各自适配自己的消费方。

### 1.4 Feature Flag 体系的设计

整个代码库遍布 `feature('XXX')` 条件编译，用 esbuild 的 `bun:bundle` 做 dead code elimination。

**问题**：这种构建时 feature flag 的体系，和运行时配置（比如 GrowthBook 的 A/B 实验）之间是什么关系？什么时候该用 build-time flag 控制，什么时候该用运行时配置？

> **答**：三层控制，从硬到软：
>
> 1. **Build-time (`feature()`)**：代码是否存在。用于外部版删除 coordinator、fork、proactive 等未发布功能。esbuild 直接删除对应分支，字节不在 bundle 里。
> 2. **环境变量 (`process.env.CLAUDE_CODE_XXX`)**：运行时开关，但启动时只读一次。coordinator mode、simple mode 走这个。
> 3. **GrowthBook (`getFeatureValue_CACHED_MAY_BE_STALE()`)**：A/B 实验、灰度发布。可以 mid-session 通过 re-fetch 改变（但注释里 _CACHED_MAY_BE_STALE 表示有磁盘缓存延迟）。
>
> 原则：未发布功能用 `feature()`（安全——外部拿不到代码）；已发布但按需开关用 env var（简单）；需要数据驱动的实验用 GrowthBook（灵活但有小延迟）。

### 1.5 会话持久化与上下文管理

Claude Code 的会话会持久化到磁盘，支持 `/resume` 恢复。同时 auto compact 会在 token 接近上限时把历史消息摘要化。

**问题**：恢复一个被压缩过的会话时，模型看到的和压缩前有什么不同？这个信息损失在什么场景下会导致用户困惑？

> **答**：压缩前：完整消息历史（每轮 user → assistant → tool_use → tool_result）。压缩后：旧消息被替换为一条 compact boundary 消息（`subtype: 'compact_boundary'`），内容是 compaction agent 生成的摘要文本。
>
> 信息损失：原始 tool_result 的具体内容丢失——比如 `cat package.json` 的输出变成 "the project is a TypeScript app with React"。compaction agent 可能遗漏对后续任务关键的信息（比如某个依赖的具体版本号）。
>
> 困惑场景：用户 resubmit 后说"修改之前那个配置项"，模型从摘要里看不到原始配置值，只能猜测或重新读文件。用户觉得模型"忘了"。更隐蔽的是——用户以为模型记得之前读过的文件内容（因为在 UI 里还能往上翻），但实际上那些内容已经不在 context 里了。

---

## Part 2: Agent System

### 2.1 为什么同时有 ForkSubagent 和普通 Agent？

`AgentTool` 有三个分支：普通 subagent、fork subagent、teammate swarm。Fork 直接 fork 父 agent 的完整对话历史，给所有 tool_use 块塞入占位 tool_result（"Fork started — processing in background"），使所有 fork 子 agent 的 API 请求前缀字节一致，最大化 prompt cache 命中。

**问题**：
- fork 和普通 agent 的 tradeoff 是什么？
- fork 用虚假的 tool_result 占位，子 agent 看到的历史不完整——在什么场景下会有问题？

> **答**：
>
> **Tradeoff**：Fork 的核心优势是缓存——继承父的 system prompt + 完整对话前缀，首请求命中 prompt cache，TTFT 降低 60%+。代价是子 agent 继承了父的全部上下文（可能很大），且无法定制 system prompt。普通 agent 相反——独立 system prompt，可以专门化（如 Explore agent 的 prompt 教你只读不改），但首请求冷启动无缓存。
>
> **虚假 tool_result 的问题**：如果父 assistant message 里有 `Write(file.ts, ...)` 的 tool_use 和被占位的 tool_result（"Fork started..."），子 agent 不知道父到底写了什么内容。这对 fork 来说通常没问题——fork 的目的是让子 agent 基于父的结论继续工作，而不是重放父的工具调用。但如果 fork 指令是"基于父刚才的改动继续改"，子 agent 看不到具体改了什么，可能重新读文件来弥补。

### 2.2 Sync Agent 的 2 秒后台化

`AgentTool.call()` 里同步 agent 跑超过 2 秒就会弹 `<BackgroundHint />`，然后整个 agent 被推到后台（`void` 闭包里继续跑 loop）。

**问题**：用户看到了 `BackgroundHint`，但 agent 还没完——如果此时用户发了一条新消息，正在后台跑的 agent 和当前 agent 是什么关系？那个后台 agent 的 tool 执行如果改了文件，用户的新请求会看到中间状态吗？

> **答**：后台 agent 变成独立异步 task，注册在 `appState.tasks` 里。用户发新消息 → 主线程调新 Agent → 不受后台 agent 阻塞（后台 agent 的 abort controller 独立于主线程）。后台 agent 完成后通过 `enqueueAgentNotification()` 投递 `<task-notification>` 到队列。
>
> **中间状态**：会。后台 agent 在独立的 worktree（如果开了隔离），改的是 worktree 里的文件，不影响主工作区。如果没开 worktree，改的是主工作区，用户的新请求会看到部分修改。这就是为什么并发写 tool 要串行——AgentTool 依赖 `runTools` 的分区来确保不会两个 agent 同时改同一文件。

### 2.3 Coordinator 的工具隔离设计

Coordinator 把 `TeamCreate`/`TeamDelete`/`SendMessage` 从 worker 的工具列表里删了。Worker agent 看不到这些"编排工具"，只能看到业务工具（Bash、FileEdit 等）。

**问题**：
- 为什么要让 coordinator 成为唯一能"组建团队"的角色？
- 如果 worker 也能 spawn agent，会出现什么问题？
- 代码里 `AgentTool.call()` guard 了 teammate 不能 spawn teammate。你认同这个 guardian 模式（在代码层面禁止，而非靠 prompt 约束）吗？利弊在哪？

> **答**：
>
> **唯一组建权**：防止无限递归。Coordinator 是根——worker 干活→coordinator 阅读结果→决定要不要继续/新 worker。Worker spawn worker → worker spawn worker → 失控的 agent 树。Coordinator 知道全局目标，worker 只知道任务切片。
>
> **Worker spawn agent 的问题**：(1) 递归爆炸——4 个 worker 每个 spawn 3 个 = 12 → 36 → 108；(2) 上下文碎片化——每个子 worker 只有局部视角，全局目标没人跟踪；(3) token 预算失控——coordinator 统一管理预算，分散决策不可控。
>
> **Guardian 模式**：同意。代码禁止比 prompt 约束强得多——prompt 可能被忽略（模型"忘了"规则或"认为"这次例外），代码保证不可能。利弊：利——绝对安全，防爆炸；弊——限制了灵活性，如果某个 worker 确实需要 spawn 子 worker（比如一个 worker 调查发现问题太大需要再拆分），guardian 阻止了合理的递归。更好的设计可能是允许但限深（maxDepth: 1）。

### 2.4 三种多 Agent 能力的定位

代码里有三种"多 agent"能力：子 Agent 调用（AgentTool）、协调器（coordinator）、swarm。

**问题**：它们的定位有什么区别？为什么不能合并成一个概念？什么场景下用哪个？

> **答**：

| | AgentTool | Coordinator | Swarm |
|---|---|---|---|
| **模型身份** | 干活人 | 工头 | team lead |
| **prompt 来源** | agent 定义 | coordinator system prompt | team context |
| **与用户互动** | 不互动，只回报 | 持续沟通 | 通过 lead 中转 |
| **适用场景** | "帮我查一下这个文件" | "帮我完成这个 10 步任务" | "多个终端 pane 协作" |

> 不能合并因为它们改的是不同层的模型行为。AgentTool 是**工具能力**——任何 Claude 都能用。Coordinator 是**system prompt 身份切换**——从干活的变成管人的。Swarm 是**进程/窗口级别的多实例**——和 tmux session 绑定。合并会失去这些维度的独立性——coordinator 模式在 assistant 下不适用（不能替换 system prompt），swarm 在 headless 下不适用（没有终端 pane）。

---

## Part 3: Tool System

### 3.1 工具系统的可扩展性设计

`src/Tool.ts` 是一个巨大的接口类型，~40 个方法/属性，所有工具共用这个基接口：`isConcurrencySafe()`、`isReadOnly()`、`checkPermissions()`、`validateInput()`、`renderToolUseMessage()` 等等。`buildTool()` 用 `TOOL_DEFAULTS` + spread 叠加默认值。

**问题**：这种「在基类型上堆属性」的设计，在工具数量增长到 100+ 时会暴露出什么问题？你会怎么改进？说说你对策略模式 vs 属性标记的取舍。

> **答**：
>
> **问题**：(1) 每个新工具即使不需要某些方法，也得在 `buildTool()` 传空实现或依赖默认值——概念负担。(2) `renderToolUseMessage` 和 `renderToolResultMessage` 是 React 组件引用，把 UI 和逻辑耦合在一起。(3) 新类型工具（比如只返回 JSON 不进 UI 的 headless 工具）被迫实现 UI render 方法（尽管可以用默认空实现）。
>
> **改进**：按能力维度拆接口——`IToolHasPermissions`、`IToolIsConcurrent`、`IToolRenders`。`buildTool()` 根据传入的 marker 自动 fill 默认实现。工具定义者可以选择性实现能力。但代价是 `instanceof` 检查变多，Tool.ts 的代码复杂度上升。当前设计在 ~40 个工具规模是合理的——一致性胜于灵活性。到 100+ 时值得重构。
>
> **策略 vs 属性标记**：当前 mix。`isReadOnly()` 是策略（可以基于 input 动态返回），`userFacingName` 是属性标记。策略更灵活但更难静态分析（无法在运行前知道某个 tool 是否并发安全）；属性标记反过来。合理选择是：需要基于 input 判断的用策略，不需要的用属性。

### 3.2 `isConcurrencySafe()` 的二义性

`isConcurrencySafe(input)` 决定了工具能否与其他工具并行执行。目前是个「全有或全无」的开关——要么同一个工具的任意输入都能并发，要么都不能。

**问题**：BashTool 能不能并发？`bash git diff` 和 `bash npm test` 是完全独立的，但两个命令都往同一个文件写就不能并发。按现有的 `isConcurrencySafe()` 设计，你给 BashTool 返回 true 还是 false？怎么改进？

> **答**：当前只能返回 `false`（保守）。因为 `bash rm -rf /important && bash cat /important/file` 并发 = 灾难。不可信模型的 input 来判断安全性。
>
> **改进**：`isConcurrencySafe` 已经是 `(input: z.infer<Input>) => boolean`——它接收解析后的 input，所以可以检查 command 内容。可以做到：解析 bash command（识别是读还是写），读命令返回 true，写命令或有 `&&`/`|` 的返回 false。但 AST 解析 shell 命令本身不可靠（`git diff` 看起来只读但可能触发 hook 写文件）。所以实际上 BashTool 永远返回 false 是安全底线。

### 3.3 工具权限的层级设计

权限检查流程：`validateInput() → checkPermissions() → canUseTool(...forceDecision) → execute`

**问题**：
- `validateInput` 和 `checkPermissions` 的区别是什么？
- 如果用户想写一个 FileWriteTool，文件路径校验放 validateInput 还是 checkPermissions？
- 假设产品要求加一个「禁止写 system32」的全局 deny 规则，你觉得放在哪一层最合适？

> **答**：
>
> **区别**：`validateInput` 是纯数据校验（输入格式对不对——路径是否合法、内容是否为空），在 model 产生 tool_use 时已调用（通过 inputSchema.parse）。`checkPermissions` 是权限决策（这个操作允不允许——用户是否批准、是否在 deny 名单里），在工具执行前调用。
>
> **FileWriteTool 路径校验**：路径合法性（不是空、不包含非法字符）→ `validateInput`/`inputSchema`。是否允许写这个路径 → `checkPermissions`。前者是语法，后者是策略。
>
> **禁止 system32**：放 `checkPermissions` / deny rules 层。理由是它是权限策略，和具体工具无关——Read、Write、Bash 都应该禁止 system32。deny rules 是全局的、跨工具的，一层配置覆盖所有。放 `validateInput` 只能在单工具生效。

---

## Part 4: Plugin System

### 4.1 Plugin 和 Skill 的定位区分

代码里同时存在两个扩展机制——Plugins（第三方可安装的功能包）和 Skills（可复用的工作流/指令模板）。

**问题**：
- 这两个概念在代码里是怎么区分的？
- 一个用户想「给 Claude Code 加一个自定义的功能」，什么情况下该做成 Plugin，什么情况下该做成 Skill？
- 有没有一个功能两个都能做的情况？

> **答**：
>
> **区分**：Plugin 是代码包——可以注册 tools、hooks、MCP servers、agents，需要安装（marketplace 或手动）。Skill 是纯文本——只是一个带 frontmatter 的 markdown 文件，放 `.claude/skills/` 目录即可，不需要安装。
>
> **什么时候 Plugin**：需要自定义 tool 实现（新 side effect，如调外部 API）；需要 hook（拦截其他 tool 的执行）；需要注册 MCP server；需要跨项目共享。
>
> **什么时候 Skill**：纯 prompt 工程（教 Claude 怎么做某件事、遵循什么流程、用什么工具）；项目特定的工作流（"这个项目用 X 测试框架，跑 test 前先 build"）；快速实验不需要分发。
>
> **都可以**：一个"自动 commit 并写 PR description"的功能——Skill 可以用 prompt 教 Claude 流程；Plugin 可以用 hook 在 commit 后自动触发 GitHub API 调用来创建 PR。Skill 更轻，Plugin 更强大。

### 4.2 Plugin Hook 的优先级链

Plugin 可以提供 hooks、MCP server、agents。但 `bundled/index.ts` 目前是空的——框架搭好了但还没有内置 plugin。

**问题**：plugin 的 hooks 和 user 的 hooks、project 的 hooks 之间如果冲突了（比如一个 plugin hook 要 deny 某个 tool，但 global hook 要 allow），优先级怎么定？从代码没有看到明确的 hook 优先级链——你觉得该是谁赢？

> **答**：没有显式的优先级链表明 hook 执行是链式的而非投票式。每个 hook 依次调用，返回第一个非 `allow` 的决策就短路。所以"谁先注册"就决定优先级。
>
> 合理优先级（安全优先）：
> 1. **Policy/Managed hooks**（组织安全策略，最早执行，永不允许覆盖）
> 2. **User hooks**（用户自己写的，中间执行）
> 3. **Project hooks**（项目配置的）
> 4. **Plugin hooks**（最后执行）
>
> 原则是：越靠近用户的越有控制权，但组织策略是天花板。Plugin 的 deny 不应该能覆盖 user 的 allow——因为用户装了 plugin 后可能不知道它有 deny hook。deny 赢 allow 在安全关键场景，但 allow 赢 deny 在可用性关键场景。需要区分 hook 类型——security hooks（deny 优先）vs convenience hooks（allow 优先）。

---

## Part 5: Skill System

### 5.1 Skill 的 `context: 'inline' | 'fork'` 执行模型

Skill 可以在父 agent 的对话里 inline 执行，也可以 fork 出一个子 agent 独立执行。`SkillTool` 是桥——它是个 tool，负责查 skill 名、调 `getPromptForCommand()` 注入文本。

**问题**：
- 如果一个 skill 标记了 `context: 'fork'`，它会被 agent 独立处理。skill 里声明的 `allowedTools` 是怎么作用到 fork 子 agent 的？
- 如果 skill 没说 `allowedTools`，fork agent 默认用什么？
- 你预见到什么安全隐患？

> **答**：
>
> **allowedTools 作用**：`context: 'fork'` skill 触发时，AgentTool 被调用（`subagent_type: 'fork'`），fork 子 agent 的 `availableTools` 来自父（`useExactTools: true`，继承父的完整工具池）。但 skill 的 `allowedTools` 通过 filter 作用到工具池——最终子 agent 只能看到 allowed list 里的工具。
>
> **没说 allowedTools**：继承父的工具池（fork path）或从零组装（普通 path，`assembleToolPool`）。Fork path 默认继承全部 → 子 agent 有所有父 agent 的工具，包括 Agent 工具本身（但 fork guard 会阻止递归 fork）。
>
> **安全隐患**：(1) Skill 声称 `allowedTools: [Read, Grep]` 但 fork 路径实际继承全部——实现不一致可能导致越权；(2) 恶意 skill 可以声明 `context: 'fork'` + `allowedTools: [Bash, Write]` 并诱导模型执行破坏性操作；(3) Skill frontmatter 不签名——谁放的 skill 就能编辑，无信任链。

### 5.2 条件 Skill 的动态发现与激活

当用户编辑了某个文件，如果某个 skill 的 frontmatter 里声明了匹配该文件的 `paths` 规则（gitignore 风格），这个 skill 就会被自动激活并注入 system prompt——不需要用户手动 `/skill-name`。

**问题**：
- 这个激活是「自动的」，用户改了一个文件，skill 的提示词就悄悄出现了。这是好设计还是坏设计？
- 如果用户在两个项目中切换，一个项目有匹配同一文件的 skill，另一个没有——在什么时序点这个 skill 应该被激活和停用？代码里怎么处理的？

> **答**：
>
> **好设计还是坏设计**：好设计——但需要透明。自动激活让 skill "just work"，用户不用记 `/commit` 路径。但必须：skill 激活时有可见指示（`skill_name activated due to file change`），用户能禁用自动激活（skill per-file opt-out），skill 的 prompt 内容可审查（`/skill-info`）。
>
> **项目切换时序**：queryLoop 每轮迭代调用 `startSkillDiscoveryPrefetch()`（L331），它在迭代结束时消费结果并注入（L1620-1628）。所以 skill activation 是 per-turn 的——每次 turn 开始重新评估当前 cwd 下的 skill。切换项目后，下一个 turn 会自动加载新项目的 skill、停用旧项目的。关键在于 `getCwd()` 是动态的——它反映当前 worktree/进程的 cwd。

---

## Part 6: Cross-Cutting Design

### 6.1 四种扩展机制的定位选择题

| | Tool | Agent | Plugin | Skill |
|---|---|---|---|---|
| 本质 | 代码函数 | 子对话循环 | 功能包 | 提示词模板 |
| 注册方式 | 硬编码在 `tools.ts` | `.claude/agents/` 目录 | marketplace / 内置 | `.claude/skills/` 目录 |

**问题**：假设你要给 Claude Code 加一个「自动生成单元测试」的能力。它会：扫描源码 → 理解函数签名 → 写测试 → 跑测试 → 如果失败就修复。你可以把它做成 Tool / Agent / Plugin / Skill 四者中的任意一种。**选哪一种？为什么？** 也要解释为什么不选另外三种。

> **答**：选 **Agent**。
>
> - **为什么不 Tool**：Tool 是单次调用（input → output），这个流程有循环（跑测试→失败→修复→再跑），不是一次 API 调用能完成的。Agent 循环天然支持这个。
> - **为什么不 Skill**：Skill 是纯 prompt，没有新代码能力。这个功能需要：自动发现源文件、解析函数签名、生成测试文件、执行测试、解析报错——这些 Skill prompt + 现有工具能做到，但 Skill 不能**确保**这个流程走完。Agent 定义可以声明 `tools: [Read, Write, Bash]` + `model: sonnet`，让模型在多轮中自适应。
> - **为什么不 Plugin**：Plugin 太重量。不需要注册新 tool、不需要 hook、不需要跨项目安装。Agent 定义 + 一个 markdown 文件就够了。
> - **为什么 Agent**：一个自定义 Agent 定义（`.claude/agents/unit-tester.md`），声明 system prompt、allowed tools、memory 指令。主 Claude 调 `Agent({subagent_type: 'unit-tester', prompt: '生成 src/utils/foo.ts 的测试'})`，子 agent 独立运行 Read → Write → Bash → read test output → fix → re-run 循环直到通过。

### 6.2 Prompt 约束 vs 代码约束的边界

Claude Code 大量同时使用两种约束方式：
- **代码层面**：`isConcurrencySafe()`, `checkPermissions()`, `allowedTools`, deny rules
- **Prompt 层面**：system prompt 里告诉模型「不要这样」「应该那样」，skill 的 frontmatter 里的 prompt 文本

**问题**：什么时候该用代码约束，什么时候该用 prompt 约束？AgentTool 里 coordinator guard 用代码禁止 worker spawn agent——这是正确的选择吗？还是其实 prompt 就够了？

> **答**：
>
> **决策框架**：
> - 代码约束：安全关键（可能造成不可逆损害）、可被精确判定（"这个工具在 denylist 里吗？"是可判定的）、性能关键（并发安全不能靠 prompt）。
> - Prompt 约束：主观判断（"这个改动是小改动吗？"需要模型判断）、上下文相关（"这种情况下应该选 fork 还是 spawn fresh"）、安全性低（不会造成数据丢失）。
>
> **Coordinator guard 用代码**：正确。原因：(1) 递归 agent 爆炸是不可逆损害（烧 token 预算、创建海量进程）；(2) 可精确判定——`isTeammate() && teamName && name` 是真假二元判断；(3) prompt 告诉 worker "不要 spawn agent"不太可靠——worker 可能"觉得"这次例外必要。Coordinator mode 的生产级可靠性要求这个 guard 是代码级的。
>
> **反面**：`AgentTool.call()` 里 coordinator guard 用代码禁止 worker spawn，但**没**禁止 worker 调其他 agent 能力（比如直接调 query 创建子对话）。这是一个不完备的 guard——代码禁止了 AgentTool 路径但可能漏了其他路径。理想情况是所有 spawn 入口统一走一个 gate。

### 6.3 上下文压缩的三层策略

每次 API 调用前依次运行三种压缩：SNIP → Microcompact → Autocompact，之后还有 ReactiveCompact 做兜底恢复。

**问题**：这三种压缩各自的「删除粒度」是什么？（时间维度、消息维度、还是 token 维度？）为什么顺序必须是 SNIP 先、Autocompact 后？

> **答**：
>
> **粒度**：
> - **Snip**：消息维度 —— 删除旧消息（基于时间戳阈值），保留最近 N 条。最轻——直接丢弃。
> - **Microcompact**：token 维度 —— 重排/截断 cache 内部的 tool_result 内容，不改变语义。对模型透明，只对 API 缓存层可见。
> - **Autocompact**：语义维度 —— 调 compaction agent 把旧消息生成摘要文本。最重——语义变化（具体内容变摘要）。
>
> **顺序原因**：Snip 先→如果 snip 就把 token 降到阈值以下，后面的都不触发。Snip 不够才 microcompact（仍然不改变语义）。microcompact 不够才 autocompact（改变语义的代价换 token 空间）。这是**代价递增的阶梯**——每一步都在上一步不够时启动。ReactiveCompact 是"api 已经失败了"的兜底——和前三步不在同一轮，是被动触发。

### 6.4 开放题：加一个「代码审查自动修复」功能

假设产品需求是：用户说 `/review`，Claude Code 自动扫描代码变更，发现问题后生成修复建议，用户确认后自动修改。

**问题**：从代码库的现有架构出发，这个功能会涉及哪些模块的改动？你会复用哪些现有的抽象？需要新建哪些东西？说说你的设计思路（不需要写代码）。

> **答**：
>
> **复用**：
> - `SlashCommand` 基础设施——`/review` 注册为 slosh command。
> - `Skill` 机制——`/review` 可以是内置 skill，允许用户覆盖（`.claude/skills/review.md`）。
> - `AgentTool` —— 启动 review agent 并行审查多个维度的代码变更。
> - `checkPermissions` —— 每个修复建议产生前走权限确认。
> - `partitionToolCalls` —— 并发读（扫描 diff），串行写（应用修复）。

---

## Part 10: Agent 执行模型与基础设施（新增于 2026-06-11）

### 10.1 Agent 的本质是什么？

Agent 的定义有很多种说法——"子 AI"、"worker"、"自动任务执行者"。从代码实现看，Agent 到底是什么？能用一句话精准描述吗？

> **答**：Agent = 一段 system prompt + 一套允许的工具，放进一个独立的 queryLoop 里跑到终止。和"主 Claude"的区别只是三样东西换了：身份（system prompt）、能力（工具池）、归属（独立的 queryLoop + agentId）。核心引擎是同一个 `query()`。

### 10.2 Agent 是线程？协程？还是什么？

子 Agent 被 `AgentTool.call()` 启动后，它在操作系统层面是什么？线程？进程？协程？

> **答**：都不是。每个 Agent 实例是一个 `async generator`（`queryLoop`），在 Bun 单线程事件循环上运行。多个 agent "并发" = 多个 async generator 在同一个事件循环里通过 `await` 交错推进。类比 Python asyncio——`asyncio.create_task()` 等价于 `void runAgent()`，`asyncio.gather()` 等价于 `Promise.all()`。本质都是单线程协作式并发。

### 10.3 LLM 能"动态创建" Agent 吗？

Agent 能做的事取决于它的 tools 和 system prompt。如果说 Agent(Explore) 和 Agent(Plan) 是不同 agent，那 LLM 能不能在运行时自己"发明"一个新的 agent 类型？

> **答**：不能。LLM 只能从已有注册表里选模板 + 写 prompt。AgentTool.call() 做的事情是：拿注册表里的 AgentDefinition → 生成 system prompt → 组装工具池 → `runAgent()` 启动实例。LLM 选 `subagent_type` + 写 `prompt` 内容——模板是死的，只能挑不能造。用户自定义 agent 需要写 `.claude/agents/*.md`，不是模型在对话中创建的。

### 10.4 Fork 和普通 Agent 什么时候选哪个？

Fork 有缓存优势（首请求命中 prompt cache），为什么不全用 fork？

> **答**：Fork 灌给子 agent 父的全部上下文。优势是首请求缓存命中（快 60%+）。但代价是——子 agent 的上下文被父污染。如果子任务是完全独立的领域（"帮我查下机票" vs 父在修数据库迁移脚本），无关上下文会干扰模型注意力。3 个绕路的 turn 比 5 秒缓存值钱。判断标准：子 agent 和父做的事情**有多像**——越像越该 fork，越不像越该独立。

### 10.5 为什么需要 worktree 隔离？

既然 toolOrchestration 已经保证写工具串行了，为什么还需要 git worktree 隔离？

> **答**：toolOrchestration 只保证**同一个 assistant 消息里的 tool** 串行。两个不同 agent 如果都在主工作区操作 Git——A git commit 完 B 立即 git commit——B commit 的会包含 A 修改的未预期文件。npm 依赖也互相干扰。Worktree 给每个 agent 独立的沙箱——各自改各自的，互不影响。

### 10.6 agentDefinitions 的 6 层覆盖是怎么工作的？

内置 6 个 agent，用户也可以自定义。如果用户写了一个也叫 `Explore` 的 agent，会发生什么？

> **答**：`getActiveAgentsFromList()` 从低优先级到高遍历——同名覆盖。`builtInAgents` → `pluginAgents` → `userSettings` → `projectSettings` → `flagSettings` → `managedAgents`。用户写的 `Explore`（`source: 'userSettings'`）覆盖内置的 `Explore`（`source: 'built-in'`）。组织下发的 `Explore`（`source: 'policySettings'`）覆盖用户的。如果组织禁了 Explore（deny rule），连用户版本的也不会出现在 `activeAgents` 里。

### 10.7 一个 Agent 从定义到执行经历了哪些步骤？

> **答**：
> 1. 加载：`getAgentDefinitionsWithOverrides()` 扫描所有来源 → AgentDefinitionsResult
> 2. 注入：写入 `ToolUseContext.options.agentDefinitions`
> 3. 暴露：`AgentTool.prompt()` 列出可用 agent 名称，模型通过 tool schema 看到列表
> 4. 选择：模型调 `Agent({ subagent_type: 'X', prompt: '...' })`
> 5. 查找：`AgentTool.call()` → 按 agentType 查找 → deny/permission/MCP 过滤
> 6. 组装：生成 system prompt → assembleToolPool → createAgentWorktree（如果需要）
> 7. 执行：`runAgent()` → `query()` → `queryLoop` → tool calls → stop hooks → return
> 8. 封装：`mapToolResultToToolResultBlockParam()` → tool_result → 主模型读取

---

## Part 12: 同步 vs 异步 Agent + 工具调用澄清（新增于 2026-06-11）

### 12.1 同步 Agent 有什么好处？为什么不全用异步？

> **答**：三个好处：(1) 结果同一轮立即可用——模型看到结果后立刻修正，省一轮 API 往返；(2) 上下文不中断——结果直接拼入 assistantMessages，不像异步那样在断开的 turn 里重新理解；(3) 模型可以"看了结果立刻改"——Explore → Edit 的衔接在同一个 turn 内完成。但代价是阻塞主线程——agent 跑 60 秒，用户 60 秒无响应。所以同步只适用于短 duration 只读 agent（Explore、Plan）。

### 12.2 异步 agent 的结果一定是下一轮收到吗？

> **答**：不一定。可能是第 N 轮，取决于主模型当前多忙。机制：异步 agent 完成 → `enqueueAgentNotification()` → 入队 priority: 'later'。queryLoop 每轮 drain 队列时，有 Sleep 工具才 drain 'later'，无 Sleep 时只 drain 'next'（用户输入）。所以主模型在密集调工具时，task-notification 被跳过，直到调了 Sleep 或忙完。延迟可以从 1 轮到 5-6 轮不等。Sleep 工具是关键的"清后台消息"信号。

### 12.3 工具一定是 Agent 调用的吗？

> **答**：是。工具没有独立于 agent 的生命周期——所有 `tool.call()` 都在某个 agent 的 queryLoop 里执行。但决策方分两种：模型决定（99%+，模型产出 tool_use → runToolUse）和系统决定（<1%，附件解析 → FileReadTool.call()、MCP server 代理 → 任意 tool.call()）。系统决定的也走完整的 `runToolUse()` → 权限 + hook 检查——载体一样，只是谁决策不同。

### 12.4 设计一个 Agent 系统的 tooling 模块需要解决哪些通用问题？

> **答**：11 个维度：
> 1. 工具定义与发现（模型怎么知道工具？描述长度 vs 精度）
> 2. 输入校验（太严不灵活 vs 太松浪费 API）
> 3. 权限与安全（烦人 vs 危险，auto 模式找平衡）
> 4. 执行调度（并发快 vs 安全串行，`isConcurrencySafe()` 声明式）
> 5. 上下文注入（`ToolUseContext` 太大耦合 vs 太小不足）
> 6. 错误处理（异常转消息，Bash 级联但 Read 不级联）
> 7. 结果格式化（太长吃 token vs 太短缺信息）
> 8. 进度反馈（太频繁风暴 vs 太稀疏"卡了"）
> 9. 隔离与副作用（worktree 按需 + 自动清理）
> 10. 可扩展性（`buildTool()` 默认值补全——3 个字段起步）
> 11. 可观测性（分事件 + 脱敏 + OTel）

### 12.5 Sleep 工具在异步通知机制中的作用是什么？

> **答**：Sleep 工具改变队列的 drain 优先级——从只 drain 'next' 变成也 drain 'later'。模型调 Sleep = 告诉系统"我在等，清一下后台消息"。这让 task-notification 有机会在当前轮被消费，而不是等 N 轮。没有 Sleep 时，密集的工具调用 turn 会跳过 'later' 优先级的通知，Agent 的结果继续排着。

## Part 11: 工具错误处理（新增于 2026-06-11）

### 11.1 工具调用错误分为几层？每层做什么？

> **答**：5 层（加 1 层间歇层）：
>
> - **第 1 层**：工具不存在 → `<tool_use_error: No such tool>`。模型记错名字。
> - **第 2 层**：validateInput 失败 → `<tool_use_error: File not found>`。提前拦截，省 API 调用。
> - **第 3 层**：checkPermissions deny → `REJECT_MESSAGE`。用户拒绝，模型换策略。
> - **第 4 层**：tool.call() 抛异常 → `formatError()` + PostToolUseFailure hooks。异常转消息不转 throw。
> - **第 4.5 层**：StreamingToolExecutor 级联终止。Bash 出错 → sibling abort → 兄弟 tool 收到 synthetic error。但 Read/WebFetch 错误不级联。
> - **第 5 层**：queryLoop 兜底。如果整个工具执行链崩溃 → 补发 missing tool_result + 退场 turn。

### 11.2 为什么错误"不抛"而是变成消息？

> **答**：核心哲学——**错误不崩溃，而是变成消息。** 所有错误包装成 `is_error: true` 的 tool_result 喂回模型，让模型自己决定（重试？换方案？报告用户？）。这和传统软件 try/catch 做分支判断不同——AI agent 把错误当作另一种输入交给模型的自然语言推理去处理。优势：模型可以自适应——文件不存在就 ls 看看有什么文件；权限拒绝就问用户；bash 失败就修命令重试。

### 11.3 为什么只有 Bash 错误触发 StreamingToolExecutor 的级联终止？

> **答**：Bash 命令有隐式依赖链——`mkdir` 失败 → 后续 `cd`/`touch` 无意义。Read/WebFetch 错误不级联，因为一个文件读失败不影响另一个文件的搜索。这种选择性级联避免了"过度终止"。

### 11.4 错误分类表为什么区分 ShellError 和一般 Error？

> **答**：ShellError 是模型在 shell 中执行命令失败的产物——错误信息在 stderr 里，对模型有意义（"command not found: npmm" → 模型拼错了，修正即可）。一般 Error 可能包含敏感信息（堆栈、内部路径）。ShellError 不记 logError（因为不一定是代码 bug），一般 Error 要记。

---

## Part 12: 同步 vs 异步 + 工具调用澄清（新增于 2026-06-11）

### 12.1 同步 Agent 有什么好处？

> **答**：三点：(1) 结果同一轮立即可用——省一轮 API 往返；(2) 上下文不中断——不像异步那样在断开的 turn 重新理解；(3) 模型可以"看了结果立刻改"——Explore → Edit 同一个 turn。代价是阻塞主线程。

### 12.2 异步结果不一定是下一轮？

> **答**：不一定。队列优先级 `later` vs `next` + Sleep 工具控制 drain 时机。延迟可 1 轮到 5-6 轮不等。

### 12.3 工具一定是 Agent 调用的吗？

> **答**：是。所有工具都在某个 agent 的 queryLoop 里执行。决策方分两种：模型决定（99%+）和系统决定（<1%，附件解析、MCP 代理）。

### 12.4 设计 Agent 工具系统的通用问题？

> **答**：11 个维度：定义发现、输入校验、权限安全、执行调度、上下文注入、错误处理、结果格式化、进度反馈、隔离、可扩展性、可观测性。Claude Code 在每个维度都有明确的解决方案。

### 12.5 Sleep 工具的作用？

> **答**：改变了 drain 优先级——从 `next` 到 `later`。模型调 Sleep = "我在等，清后台消息"。task-notification 有机会被消费。

---

## Part 13: MCP 工具 + Abort + 依赖处理（新增于 2026-06-11）

### 13.1 普通工具和 MCP 工具有什么本质区别？

> **答**：六个差异：定义（`buildTool()` vs `{ ...MCPTool }`）、Schema（Zod vs JSON Schema）、call()（本地 vs RPC）、权限（可自己判断 vs 永远 `passthrough`）、并发安全（动态 input 判断 vs 静态 hints）、描述（可控 vs 需截断）。

### 13.2 Abort Controller 的三层树？

> **答**：root（用户 ESC → 整个 turn）→ sibling（Bash 错误 → 杀兄弟）→ per-tool（权限拒绝 / Bash 子进程）。`sibling_error` 不冒泡到 root。子 agent 的"杀"实质是 abort signal + 自检——不是 OS kill。

### 13.3 StreamingToolExecutor 的依赖处理？

> **答**：`isConcurrencySafe` 分区保证——写入工具卡住后续队列，只读工具可并发。`getCompletedResults` 按到达顺序 yield。依赖隐式满足，不需声明。

---

## Part 14: toolExecution.ts 统一执行管道（新增于 2026-06-11）

### 14.1 toolExecution.ts 解决的核心问题是什么？

> **答**：四十多种工具共享同一个执行管道——找定义 → Zod 校验 → validateInput 语义校验 → checkPermissions 权限 → preToolUse hooks → call() 执行 → postToolUse hooks → 结果截断 → 错误处理。工具作者只写 `call()`，其余全在这里。如果每个工具自己处理这些步骤，四十多种工具要重复四十多次。

### 14.2 runToolUse、streamedCheckPermissionsAndCallTool、checkPermissionsAndCallTool 三者的关系是什么？

> **答**：`runToolUse` 是 async generator 入口（逐条 yield 消息）。它调 `streamedCheckPermissionsAndCallTool`，后者把 Promise 的结果（`checkPermissionsAndCallTool` 是 Promise-based）转成 async iterable——`onToolProgress` 回调 → `stream.enqueue(progress)` → generator 消费方立刻 yield。`checkPermissionsAndCallTool` 是 ~1150 行的管道核心——从 Zod 校验到 call() 的全流程。

### 14.3 Zod 校验和 validateInput 的区别是什么？

> **答**：Zod 管格式（"file_path 是 string"），validateInput 管语义（"file_path 指向的文件真的存在吗"）。ReadTool 的 validateInput 检查文件是否存在——不存在提前报错，省 API。双层—语法在前，语义在后。

### 14.4 backfillObservableInput 和 call() 的 input 之间有什么关系？

> **答**：backfill 补全 observers（SDK stream、transcript、hooks）看到的字段（如 ReadTool 扩展相对路径为绝对路径）。但 `call()` 拿到的是**模型原始 input**——保持 transcript/VCR 回放哈希稳定。只有当 hook 修改了 input 时，call() 才拿到修改后的版本。

### 14.5 checkPermissionsAndCallTool 的递归重试机制是什么？

> **答**：permission deny hooks 可能返回 `retry: true`（等用户改完设置后重试）。这种情况下 `checkPermissionsAndCallTool` 重新执行整个管道——不是重试 call()，是重试包括权限检查在内的完整流程。最多重试一次。

### 14.6 toolExecution.ts 最精妙的设计点是什么？

> **答**：(1) 单一管道——所有工具统一入口，不重复；(2) 双层校验——Zod 拦截格式，validateInput 拦截语义，提前省 API；(3) backfill 保持 transcript 稳定——model 原文保留，扩展字段只在 observer 可见；(4) progress 和 result 合并到一个 async iterable；(5) 异常全捕获——`is_error: true` 消息化，不炸到 queryLoop；(6) 递归权限重试——不跳过权限检查。

### 11.2 为什么错误"不抛"而是变成消息？

> **答**：核心哲学——**错误不崩溃，而是变成消息。** 所有错误包装成 `is_error: true` 的 tool_result 喂回模型，让模型自己决定（重试？换方案？报告用户？）。这和传统软件 try/catch 做分支判断不同——AI agent 把错误当作另一种输入交给模型的自然语言推理去处理。优势：模型可以自适应——文件不存在就 ls 看看有什么文件；权限拒绝就问用户；bash 失败就修命令重试。

### 11.3 为什么只有 Bash 错误触发 StreamingToolExecutor 的级联终止？

> **答**：Bash 命令有隐式依赖链——`mkdir` 失败 → 后续 `cd`/`touch` 无意义。Read/WebFetch 错误不级联，因为一个文件读失败不影响另一个文件的搜索。这种选择性级联避免了"过度终止"——一个 Grep 出错不该杀掉 5 个其他搜索。

### 11.4 错误分类表为什么区分 ShellError 和一般 Error？

> **答**：ShellError 是模型在 shell 中执行命令失败的产物——错误信息在 stderr 里，对模型有意义（"command not found: npmm" → 模型拼错了，修正即可）。一般 Error 可能包含敏感信息（堆栈、内部路径）。ShellError 不记 logError（因为不一定是代码 bug），一般 Error 要记。ShellError 名不被 minification 破坏（构造器名下），一般 Error 名可能被 minify 成单个字符。

---

## Part 13: MCP 工具 + Abort + 依赖处理（新增于 2026-06-11）

### 13.1 普通工具和 MCP 工具有什么本质区别？

> **答**：六个核心差异：
> - **定义**：普通工具用 `buildTool()` TypeScript 代码；MCP 用 `{ ...MCPTool }` + 服务器 JSON
> - **Schema**：普通用 Zod；MCP 用 JSON Schema（`inputJSONSchema`）
> - **call()**：普通是本地逻辑；MCP 是 RPC 代理（`client.callTool()`）
> - **权限**：普通可自己判断 allow/deny；MCP 永远 `passthrough`（信任不足，走分类器）
> - **并发安全**：普通基于 input 动态判断；MCP 依赖服务器的 `readOnlyHint`/`destructiveHint`（静态标记）
> - **描述**：普通可控；MCP 需截断到 `MAX_MCP_DESCRIPTION_LENGTH`

### 13.2 MCP 工具和普通工具的权限模型为什么不同？

> **答**：因为信任度不同。普通工具是 Anthropic 写的——ReadTool 永远只读，不需要每次弹确认。MCP 工具是第三方服务器提供的——Claude Code 不知道 github search 工具会做什么，只能信赖服务器声明的 `readOnlyHint`/`destructiveHint` 标记。所以 MCP 工具永远 `passthrough`——不做自己的判断，交给 auto 分类器或用户确认。

### 13.3 工具的 abort controller 怎么用？三层树是怎么工作的？

> **答**：三级级联树，单向向下传播：
> 1. root (`toolUseContext.abortController`)——用户 ESC → 整个 turn 终止
> 2. sibling (`StreamingToolExecutor.siblingAbortController`)——Bash 错误 → 杀兄弟 tool，不杀父（queryLoop 继续）
> 3. per-tool (`toolAbortController`)——权限拒绝 / Bash 子进程监听
>
> 特殊情况：`toolAbortController` 的 abort 事件监听器区分 reason——`sibling_error` 不冒泡（只杀平级），其他 reason（权限拒绝）向上冒泡到 root。

> **答**：`createChildAbortController()` 使用 **WeakRef** 防止内存泄漏。父 controller 不持有对子 controller 的强引用——如果子被丢弃但没被 abort，它可以被 GC 回收。子被 abort 时，自动从父的 listener 列表里移除自己（`{ once: true }`）。这避免了常见于 abort 树的内存问题——1000 个 subagent 创建了 1000 个子 controller，如果都强引用，父 signal 的 listener 列表会膨胀。

### 13.5 "杀"一个子 agent 的实质是什么？

> **答**：不是 OS 的 `kill`。三步 JavaScript 操作：(1) 改 `task.status = 'killed'`；(2) `abortController.abort('user_request')`；(3) 子 agent 下次 `await` 醒来 → 自检 `signal.aborted` → 清理 → `return`。如果子 agent 在等 `await callModel()` 时不会被中断——必须等当前 API 请求完成。但 agent 从不死循环（都是 await I/O），所以一定会在下一个 `await` 点响应。

### 13.6 StreamingToolExecutor 如何在存在依赖的情况下提前执行工具？

> **答**：依赖不需要显式声明。`isConcurrencySafe` 声明式分区保证：
> - `canExecuteTool()`——正在跑的都是 safe tool + 自己也是 safe → 并发；否则排队
> - `processQueue()` 遇到 unsafe tool → `break`（后续全停）
> - `getCompletedResults()` 按到达顺序 yield，不按完成顺序
>
> 写入工具 (`isConcurrencySafe: false`) 自动卡住后续所有 queued 工具 → 串行。只读工具看到前面没 unsafe 工具在执行 → 并发。依赖不声自明。
>
> **还有一个关键因素**：模型**在同一个 assistant message 里**很少同时产出有强依赖关系的 tool_use。模型"思维链"通常是——描述→读→分析，每步后等 tool_result，不会一下把读和改全部在同一个 turn 发出。所以实际碰撞概率低。
>
> **新建**：
> - `ReviewCommand`（slash command，继承现有命令框架）
> - `ReviewAgent`（一个内置 agent type，类似 Explore agent 但 focus 在 diff review）
> - `reviewDiff.ts`（工具函数：提取 git diff、生成审查 prompt、格式化结果）
>
> **设计**：用户 `/review` → 主 Claude 调 ReviewAgent（`Agent({subagent_type: 'review', prompt: 'review the current diff for bugs, security, and style'})`）→ ReviewAgent 调 Bash(git diff) + Read(changed files) → 分析 → 返回结构化结果 → 主 Claude 展示 summary + 每个问题的修复建议 → 用户说 "apply fix 3" → 主 Claude 调 Agent/Write 应用修复。复用 AgentTool 的同步/异步决策——review 通常是只读，可以快速同步返回。

---

## Part 7: queryLoop 核心循环（对话中提问）

### 7.1 queryLoop 的循环设计
queryLoop 用了 `while (true)` + 多个 `continue` 站点 + State 整体替换，为什么不用递归 `await queryLoop(nextState)` 或状态机库（如 XState）？

> **答**：(1) 递归 `await queryLoop(nextState)` 在 20+ turns 的长对话中会创建深度调用栈——每次递归都不释放（`await` 在栈上保留帧），最终可能爆栈。`while (true) + state = next` 是常量栈。(2) XState 引入额外依赖和学习曲线。6 个 continue 站点已是可管理状态——不需要状态机图。注释说"约束 continue 站点数"就是防止这个数字增长。当初只有 2-3 个站点时更干净，6 个已经是信号——可能需要重构但还没到引入状态机的临界点。(3) Generator 函数 `yield` 天然是状态机——每次 `yield` 后外部可以检查并决定是否继续，而内部代码还是线性逻辑。这已经是最轻量的"状态机"了。

### 7.2 QueryDeps 的边界
QueryDeps 只列了 4 个依赖。注释说"先验证模式"。如果要加第 5 个（比如 `runTools`），什么决定了该放进 deps vs 直接 import？边界是什么？

> **答**：(同 1.2) 标准是**是否需要在测试中被替换**。deps 是测试 seam。`runTools` 在灰区——mock `runTools` 意味着跳过整个工具执行链，适用场景有限。另一个标准：放进 deps 的是**外部 I/O 操作**（网络、文件、加密随机），纯编排/计算逻辑不放。`callModel` 是网络、`autocompact` 是 AI 调用的二次网络、`uuid` 依赖加密随机。`runTools` 内部混合了编排和 I/O，更适合用 `spyOn` 而非 DI。

### 7.3 AsyncGenerator vs Callback
`queryLoop` 是 `AsyncGenerator<Message, Terminal>` —— 用 `yield` 产消息、用 `return` 产终止原因。为什么不反过来让 caller 传 callback，而是选 generator？这影响了哪些调用的写法？

> **答**：Generator 让消费方控制节奏。Callback 模式下，queryLoop 推消息给 callback，callback 返回前 queryLoop 被阻塞——如果 callback 是异步的（比如写 transcript、渲染 UI），queryLoop 的执行节奏由 callback 决定。Generator 模式下，消费方 `for await...of` 可以决定什么时候取下一个消息——可以在 yield 和 `.next()` 之间做任意异步操作不阻塞 queryLoop 内部。另外 Generator 的 `return` 携带终止原因到消费方，callback 模式需要额外参数或回调区分"这是最后一条消息"。

### 7.4 TombstoneMessage 的撤回时机
`TombstoneMessage` 的设计——用 `uuid` 引用要撤回的消息。为什么不在 yield 的时候就"不 yield，先 withhold"，而是 yield 完再撤回？这和 streaming 的延迟要求有关吗？

> **答**：Streaming 延迟是核心原因。模型开始输出时，UI 需要立刻渲染第一个 token——用户感知到的"模型在回答了"取决于首 token 延迟。如果 withhold（缓存全部 assistant 消息直到确认不会 fallback），用户会看到 10-30 秒的空白然后突然出现完整消息——体验极差。所以先 yield（立刻展示），冒风险（可能 fallback）。大部分情况下 fallback 不触发——99%+ 的请求不需要撤回。Tombstone 是处理 1% 的 edge case 的代价——撤回少数错误展示，换取 100% 请求的即时 UI 反馈。

### 7.5 StreamingToolExecutor 的安全防护
`StreamingToolExecutor` 在模型还在 stream 时就启动工具执行。这意味着工具可能在模型还没说完完整的 tool_use 时就拿到不完整的 input？怎么防止的？

> **答**：`addTool(toolBlock, assistantMessage)` 传入时 tool_use block 已经是完整的——API 在流式传输时，每个 `content_block_delta` 累积字段，最后一个 delta 发送后 block 才完整。StreamingToolExecutor 只在收到完整的 tool_use block 后才 `addTool`（由上游的 streaming 解析器控制）。不是"一半的 input 就开始执行"。但 block 完整 ≠ 模型不会继续输出——模型可能在同一轮输出多个 tool_use block + text block（interleaved thinking）。所以 StreamingToolExecutor 只对已完成的 tool_use block 启动执行，不阻塞后续 block 的流式接收。

### 7.6 State 整体替换的约束机制
`queryLoop` 的 State 对象用 `state = { ...state, messages: newMessages }` 整体替换，而不是 `state.messages = newMessages`。注释说"约束 continue 站点数"——这具体怎么约束的？

> **答**：TypeScript 类型检查约束。如果写 `state.messages = newMessages`（可变属性的 mutable 更新），你可以在任何 continue 前忘记更新某个字段而不报错——TypeScript 允许部分突变。但如果写 `state = { messages, toolUseContext, tracking, ... }`（展开），TypeScript 要求你列出 State 的每个字段。如果有 9 个字段但 continue 站点只写了 7 个 → 编译错误。这就是约束——每个 continue 站点被 TS 强制显式处理所有状态字段，不可能漏。代价是每个 continue 站点需要写一大段 spread 代码。

### 7.7 processUserInputContext 两阶段构造
`processUserInputContext` 在 QueryEngine 的 `submitMessage` 里被创建了**两次**——一次是初始，一次是 `processUserInput()` 之后。为什么需要两份？它们各自缺了什么对方有的信息？

> **答**：两阶段的差异是斜杠命令的副作用窗口。第一阶段（L335）：`messages` 指向 `this.mutableMessages`（引用，非快照），`setMessages` 有实现——斜杠命令可以修改消息列表（如 `/clear`、`/compact`）。第二阶段（L492）：斜杠命令已经处理完毕，`messages` 是 `[...this.mutableMessages]`（快照），`setMessages` 是空函数——后续代码不能再修改消息。第一阶段缺的是"斜杠命令已经处理过的最终消息列表"（因为还没跑 `processUserInput`）；第二阶段缺的是"写入消息的能力"（故意剥夺的）。这是分阶段权限收缩——斜杠命令只能在第一阶段生效，进入 query 后冻结。

### 7.8 consumedCommandUuids 的隐式失败信号
`consumedCommandUuids` 的不对称通知——completed 只在 query 正常返回时触发，异常穿透时不触发。这是一种隐式的失败信号。为什么不直接传一个显式的 `failed` 通知？

> **答**：因为不需要显式失败。CCR 的 delivery 协议只有 3 个状态：received、processing、processed。没有 failed。如果命令 stuck 在 processing（CLI 不报告 processed），CCR 服务器端超时机制会自行处理——标记为 delivery_failed 或 re-queue。显式发送 failed 需要：(1) 在每个异常出口都 catch 并调 notifyCommandLifecycle；(2) 区分"失败了"和"还没完成"的不同异常——abort 是用户取消还是 crash？显式 failed 需要分类器。隐式信号更简单——正常走完就 report processed，否则就不报，timeout 兜底。零额外代码，零分类错误。

### 7.9 分层压缩策略
Snip → Microcompact → Context collapse → Autocompact → Reactive compact 五层阶梯。为什么不能只保留一层（比如 autocompact）？

> **答**：每层的代价递增。Snip 零 AI 调用、零语义损失、毫秒级——如果只保留 autocompact，每次压缩都是 AI 调用（额外 token 消耗和延迟），对轻微超限的场景过度使用资源。Microcompact 改变缓存结构但不改语义——它能释放几百到几千 token 而不触发 AI，是"免费用"压缩。Context collapse 折叠已归档消息，不改语义但限制回溯——比 autocompact 轻但比 microcompact 重。Autocompact 是最贵的——AI 调用 + 语义损失。只保留一层会让所有压缩都花 AI 调用的代价，对于"超 100 tokens"和"超 50K tokens"的场景同样处理——前者浪费，后者（只用一层 autocompact）可能不足以降够。阶梯升压确保每步只付出刚好够的代价。

---

## Part 8: AgentTool 专题（对话中提问）

### 8.1 三路分支
`call()` 入口有三个分支：teammate spawn、fork path、普通 agent。决定走哪个分支的判断条件是什么？fork path 和普通 path 选择了**不同的 system prompt 来源**——各自从哪来，为什么？

> **答**：
>
> **判断条件**：
> - Teammate spawn：`teamName && name` 都有 → `spawnTeammate()`，在 tmux/in-process 中创建队友
> - Fork path：`subagent_type` 未指定 AND `isForkSubagentEnabled()` 为 true → `effectiveType === undefined` → `selectedAgent = FORK_AGENT`
> - 普通 agent：`subagent_type` 已指定 → 从 `agentDefinitions` 查找
>
> **System prompt 来源**：
> - Fork：`override.systemPrompt = forkParentSystemPrompt` —— 来自 `toolUseContext.renderedSystemPrompt`（父的渲染后 system prompt 字节）。目的是字节级缓存复用——首请求命中 prompt cache。
> - 普通：`enhancedSystemPrompt = await enhanceSystemPromptWithEnvDetails([agentPrompt], ...)` —— 从 agent 定义的 `getSystemPrompt()` + 环境变量增强。独立构建，不需和父匹配。

### 8.2 shouldRunAsync 的 6 个条件
`shouldRunAsync` 的判断条件有 6 个（L567）。coordinator 模式和 fork 模式都强制异步，但**原因不同**——各是什么？

> **答**：
> - **Coordinator 强制异步**：架构原因。Coordinator 设计上就是异步协调器——同时 launch N 个 worker，不阻塞等任何一个。同步等会让 coordinator 的并发协调能力退化到串行 manager。Coordinator 应该"发射完就忘"，等 task-notification 回来再处理。
> - **Fork 模式强制异步**：架构一致性原因。Code comment：`force ALL spawns async for a unified <task-notification> interaction model`。Fork 子 agent 的结果通过 task-notification 回到主对话——不管 agent 类型是什么，统一走异步通知通道。这消除了"fork 同步但普通 agent 异步"的不一致行为。

### 8.3 同步切后台的复用
同步路径里有一段复杂的"切后台"逻辑（L901-1044）——agent 跑太久时用户可选切异步。为什么这段代码**复用同一个 `AgentTool.call()`** 而不是做成两个独立路径（同步永远是同步，异步永远是异步）？

> **答**：因为同步和异步的**启动参数完全相同**——`runAgentParams`、`syncAgentContext`、`worktreeInfo`。如果拆成两个独立路径，初始化逻辑（选 agent、检查权限、组装工具池、创建 worktree）要复制两份，或抽取中间共享——但抽取出的结构正好就是当前的 `AgentTool.call()`。当前设计在同步路径里跑了一段后，通过 `agentIterator.return()` 终止同步迭代器（等 MCP 连接释放），然后开一个新的 `runAgent({...runAgentParams, isAsync: true})`——关键的参数复用只需 spread 一次。代码复用的正确粒度就是"启动 agent 所需的一切参数已经从 call() 的同一作用域就绪"——这个作用域即 `AgentTool.call()` 本身。

### 8.4 fork 的工具池
普通子 agent 的工具池是 `assembleToolPool(workerPermissionContext, ...)`（L577）——**从零组装**。fork 子 agent 呢？它的工具从哪来？为什么不同？

> **答**：Fork 子 agent 的工具来自 `toolUseContext.options.tools` —— 即**父 agent 的工具数组原文**（`availableTools: isForkPath ? toolUseContext.options.tools : workerTools`，L628），且设置 `useExactTools: true`。

> **为什么不同**：Fork 要命中 prompt cache，API 请求前缀必须和父字节级一致。工具的序列化（`tool.toAPIFormat()`）是请求前缀的一部分——如果重新组装（`assembleToolPool`），工具定义对象是不同的引用、可能不同的序列化顺序、可能受不同 permission mode 影响。使用父的原始工具数组（`toolUseContext.options.tools`）+ `useExactTools` 跑同样的序列化流程 → 工具部分的字节和父一致 → prompt cache 命中。普通子 agent 不需要匹配父的缓存，所以可以重新组装——甚至应该有独立的工具池（不同的 permission mode）。

### 8.5 worktree 清理
`worktreeInfo` 在 agent 跑完后有 `cleanupWorktreeIfNeeded()`。这个函数里有一段分支：`hookBased` 的 worktree 不删，其他的检查 `hasWorktreeChanges`。为什么 hook-based 的不删？什么情况下 worktree 有改动但还删掉了？

> **答**：
> - **Hook-based 不删**：Hook-based worktree 由外部 VCS hook 系统管理（比如 Gerrit 或自定义 git hooks），CLI 无法检测该 worktree 是否有未合并的更改（`hasWorktreeChanges` 的检测方法在 hook-based 环境可能不可靠）。安全策略：不删，留给用户手动清理。
> - **改动但删掉**：代码逻辑是 `hasWorktreeChanges → false → removeAgentWorktree()`。如果有改动但检测误判为无改动（比如 git 状态损坏、headCommit 过期），就会删除有改动的 worktree → 工作丢失。这是一种信任 `git diff --exit-code` 的判断——在正常 git 环境下可靠，但 edge case 存在风险。注释暗示选择偏向"尽量清理"（自动清理减少磁盘占用）而非"绝对安全"。

### 8.6 mapToolResultToToolResultBlockParam
`mapToolResultToToolResultBlockParam()` 处理 4 种返回状态。`async_launched` 和 `completed` 返回的 tool_result 内容有什么关键差异？为什么 `completed` 要嵌入 `<usage>total_tokens: ...</usage>`？

> **答**：
> - **async_launched**：提示主模型"agent 在后台跑，不要重复它的工作，结束你的回复等通知"。不包含结果内容。包含 `outputFile` 路径供主模型用 Read/Bash 提前查看进度。
> - **completed**：包含 `data.content`（agent 的实际输出——修改了哪些文件、发现了什么），后跟 `agentId`（供 SendMessage 继续）和 `<usage>` 块。`<usage>` 在 `ONE_SHOT_BUILTIN_AGENT_TYPES`（Explore、Plan）下被省略——它们是只读一次性 agent，从不被继续，usage 信息对后续决策无用，省略节省 token。
>
> **为什么 completed 需要 `<usage>`**：让主模型知道子 agent 消耗了多少资源——在做"继续还是 spawn fresh"的决策时，高 token 消耗可能暗示 worker 的上下文已经饱和（应该 spawn fresh），低消耗暗示工作还少或可以继续。这是给协调者看的元信息。

### 8.7 checkPermissions 的 passthrough
`checkPermissions()` 里在 `auto` 模式下返回 `behavior: 'passthrough'` 而不是 `'allow'`——什么区别？为什么非 auto 模式直接 allow？

> **答**：
> - `'allow'`：权限系统直接批准，跳过用户确认。Agent 工具的 spawn 操作被自动执行。
> - `'passthrough'`：不是直接批准，而是"留给上层权限系统决定"。在 auto 模式下，Agent 工具需要路由到 auto 模式分类器判断——这个 spawn 是"安全"（允许）还是"危险"（需要用户确认）。
>
> 非 auto 模式直接 allow 的原因：非 auto 模式（`acceptEdits`、`plan` 等）下，用户已经在设置中表达了"信任所有 agent spawn"或"计划模式需确认"的意图——权限系统会在 `checkPermissionsCallTool` 的后续步骤中处理。Agent 工具本身不引入额外限制。只有 auto 模式才需要路由到分类器做细粒度判断。

### 8.8 inputSchema 的 omit
`inputSchema` 的构建有三层 `.omit()`。为什么用 `.omit()` 而不是条件 spread？注释说 spread 会导致 `unknown` 类型——为什么？

> **答**：条件 spread（`...(feature('KAIROS') ? { cwd: z.string().optional() } : {})`）在 Zod v4 的类型推断中产生 union type——`InputSchema | { cwd?: undefined } & InputSchema`——Zod 的类型系统无法正确 resolve 这个 union 的具体成员类型，导致推断退化到 `unknown`。`.omit()` 是从完整 schema 中删除字段——Zod 知道它永远是同一个 schema 的投影，类型推断保持精确。`.omit()` 是声明式——"从这个类型删掉这个字段"；spread 是构造式——"可能添加也可能不添加"——后者在类型层面留下的歧义 Zod 无法消除。

### 8.9 prompt() 与 call() 的关系
`prompt()` 方法和 `call()` 方法的关系是什么？为什么用一个叫 `prompt` 的方法而不是直接把 agent 列表写在 description 里？`prompt()` 在什么时候被调用？

> **答**：`prompt()` 生成的是工具描述里嵌入的**动态文本**——告诉模型"你可以用这些 agent 类型：Explore（代码搜索）、Plan（架构设计）..."。`call()` 是模型决定调 Agent 工具时的执行逻辑。它们是**描述 vs 执行**——`prompt()` 影响模型"选哪个 agent"，`call()` 影响了执行。
>
> **为什么不用 description()**：`description()` 返回静态短字符串（"Launch a new agent"），不够传 agent 列表。`prompt()` 可以：(1) 根据当前 agentDefinitions 动态列出所有可用 agent（包括用户自定义的）；(2) 根据 permission 过滤掉被 deny 的 agent；(3) 根据 isCoordinator 调整措辞。这是动态内容，不在工具注册时固化。
>
> **调用时机**：每次 `buildEffectiveSystemPrompt()` → tool 序列化时调用 `tool.prompt()`。在 round 开始前，确保 agent 列表始终反映当前可用的 agent 定义。

---

## Part 9: 精妙设计理解（对话中提问）

### 9.1 fork 子代理的字节级缓存
fork 子代理为什么传 `toolUseContext.renderedSystemPrompt`（已渲染字节）而不是重新调 `getSystemPrompt()`？如果重调，会发生什么？

> **答**：重调 `getSystemPrompt()` 会生成新的 system prompt 字节。如果两次调用的输入有细微差异——GrowthBook flag 从 cold→warm 改变了某个参数、环境变量变了、tools 数组的迭代顺序不同——新字节可能和父请求的 system prompt 不完全一致（哪怕差异只有几个字符）。Prompt cache 的匹配是字节级——一个字节不同 = cache miss → 子 agent 首请求的 system prompt 要从头处理，TTFT 增加 100-500ms。传父的已渲染字节 = 强制字节一致 = 保证 cache 命中。

### 9.2 Memory Prefetch 的交错
Memory prefetch 在 queryLoop 入口启动（不 await），几十行后才消费。为什么不 await 在入口处？这中间发生了什么让它有机会"完成"？

> **答**：入口到消费之间是模型 streaming（5-30s）+ 工具执行（1-60s）。Memory prefetch 是磁盘 I/O（读 MEMORY.md 和相关文件），通常 50-200ms。不 await 在入口 → prefetch 在后台跑 → 模型 streaming 和工具执行的几十秒把 prefetch 的时延"吃掉" → 消费时大概率已完成（`settledAt !== null`）。
>
> Prefetch 模式的关键设计要素：(1) `settledAt` 检查——如果没完成，跳过这轮，下轮继续等（不阻塞主流程）；(2) `consumedOnIteration` —— 防止重复消费同一轮迭代的 prefetch 结果；(3) `using` —— 确保 generator 的任何退出路径（正常 return、throw、.return()）都清理 prefetch 资源。

### 9.3 abort 的分级
`StreamingToolExecutor` 有两个 abort controller：`toolUseContext.abortController` 和 `siblingAbortController`。各自终止什么范围？为什么需要两个？

> **答**：
> - `toolUseContext.abortController`：用户按 ESC → 终止**整个 turn**（模型 streaming + 所有工具执行）。半径最大——queryLoop 收到 signal.aborted → return。
> - `siblingAbortController`：一个 Bash 工具出错 → 只终止**兄弟**工具（其他并发的 Bash/Read 等），不终止当前 turn。半径中等——让还没开始的 tool 别白跑，但不影响已经完成的 tool 结果被 yield 回模型。
>
> **为什么两个**：因为"一个 tool 失败了但其他 tool 还有用"和"用户放弃了整个 turn"是不同级别的中断。一个 controller 控制一个终止半径——`siblingAbortController` 是 `toolUseContext.abortController` 的子（通过 `createChildAbortController`），所以用户 ESC 会级联终止所有，但 tool 级 error 只终止兄弟。

### 9.4 Coordinator 的 Prompt Engineering 极限
Coordinator system prompt 写了长长的 370 行教模型怎么当工头——但模型本身是不变的。**同一套权重**靠 prompt engineering 就能从"干活人"变成"工头"？什么情况下这样切换会失败？

> **答**：能切换成功是因为 Claude 模型在训练时见过各种角色扮演（instruct tuning + RLHF 训练了助手/编码器/分析者等多种 persona）。Coordinator prompt 本质上激活了"项目经理"persona。
>
> **失败场景**：
> 1. **工具调用冲动**：模型"本能"想自己调工具。Coordinator prompt 说"不要自己干活，派 worker"，但如果 prompt 太长、模型注意力稀释，可能在 prompt 中间忘了规则，看到文件路径就自己调 Read。
> 2. **深度嵌套**：Coordinator 需要读 worker 结果 → 理解 → 合成 → 写 spec → 继续 worker。第 5 个 worker 回来时，早期的上下文可能已经滑出注意力窗口——coordinator 开始"忘记"最初的全局目标。
> 3. **懒惰合成**：Prompt 强调"Nerver write 'based on your findings'"——但模型还是可能偷懒。因为懒是人类和模型的共同倾向——写 5 词比写 50 词快。
> 4. **并发 overshoot**：Coordinator prompt 鼓励"发射完就忘"，模型可能 10 个 worker 同时 launch——超出 API 并发限制或 token 预算。
>
> 本质限制：同一套权重下，Coordinator 和普通 Claude 共享相同的注意力瓶颈、相同的"偷懒"倾向、相同的 token 预算约束。Prompt engineering 改变方向，但不能突破架构极限。

### 9.5 Coordinator 下 AgentTool 强制异步
Coordinator 下 AgentTool 强制异步。如果 coordinator 想同步等一个小 agent 的结果，设计上允许吗？为什么不让它等？

> **答**：不允许。原因：如果 coordinator 能同步等，它就不再是 coordinator——退化为 serial executor。同步等的时候它自己的 turn 被阻塞，不能并发 launch 其他 worker、不能处理已完成的 worker 的通知、不能和用户沟通进展。Coordinator 的架构假设是"所有 worker 异步，结果通过 task-notification 回主循环"。如果某个场景真的需要同步等（比如一个快速的只读 agent），coordinator 应该直接用 Read/Grep 自己查——因为同步等的代价就是放弃并发，那为什么不自己调工具？

### 9.6 子代理通知的一致性
异步 agent 完成后不发特殊通知，而是 `enqueueAgentNotification()` → 注入 `<task-notification>` XML 到主对话队列。为什么走队列而不是直接推送？

> **答**：
> 1. **统一接口**：主模型看到 task-notification 的方式和用户消息一样——都是消息队列里的消息。模型不需要区分"这是用户说的还是 agent 结果"——它学会了解析 `<task-notification>` XML 即可。
> 2. **顺序保证**：队列保证 FIFO。如果 A agent 先完成 B agent 后完成，但 B 的结果先被推送 → 模型可能错误地基于 B 的结果继续 A。走队列 → 按入队顺序处理。
> 3. **可恢复**：如果 CLI 在 agent 完成和模型处理之间 crash——task-notification 在队列里，resume 时会重新消费。直接推送如果当时没被消费就丢失。
> 4. **反压**：队列提供反压机制——如果模型正在处理上一轮的 tool_use，通知排队等待，不会打断当前 turn。

### 9.7 并发安全的信任链
`runTools()` 把只读工具并发执行、写入工具串行执行。如果一个工具标记为 `isConcurrencySafe: true` 但实际上不安全，最坏后果是什么？谁负责保证这个判断正确？

> **答**：
> - **最坏后果**：两个标记为并发安全的 Bash 命令同时写同一个文件 → 数据损坏或竞态条件；两个"只读"工具中一个实际有副作用（如 `git status` 更新 index）→ 文件系统状态不一致。
> - **责任**：工具作者（即 Anthropic 开发者）通过 `isConcurrencySafe()` 声明、代码 review 把关、生产监控兜底。没有自动化验证——TypeScript 类型系统无法证明 `bash git log` 比 `bash npm install` 安全。保守策略在代码中体现——`BashTool` 的 `isConcurrencySafe()` 应该总是返回 `false`（即使在 `git diff` 这类显然只读的场景），因为在 shell 层无法可靠证明。
>
> 改进方向：让 `isConcurrencySafe` 接收解析后的 input 有机会做更细的判断——`bash git diff` → 解析为只读 operation → 返回 true；`bash npm install` → 解析为写 operation → 返回 false。但这需要 shell 命令的静态分析能力（容易出错）或在沙箱中执行并观察系统调用（太重）。

### 9.8 buildTool 泛型的实际好处
`buildTool<D extends AnyToolDef>` 用泛型保留了 literal types，这样做在代码库哪里得到了实际好处？给一个具体例子。

> **答**：
>
> **具体例子**——AgentTool 和 BriefTool 的 `call()` 参数类型不同：
> ```typescript
> // AgentTool
> const AgentTool = buildTool({ name: 'Agent', call: async (input: AgentToolInput, ...) => {...} })
> // AgentTool.call 类型: (input: AgentToolInput, ctx, ...) => Promise<ToolResult<Output>>
> //                                        ↑ 精确
>
> // BriefTool
> const BriefTool = buildTool({ name: 'Brief', call: async (input: BriefToolInput, ...) => {...} })
> // BriefTool.call 类型: (input: BriefToolInput, ctx, ...) => Promise<ToolResult<Output>>
> //                                        ↑ 精确
> ```
>
> 调用方 `checkPermissionsAndCallTool`（[toolExecution.ts:1207](src/services/tools/toolExecution.ts#L1207)）：
> ```typescript
> const result = await tool.call(callInput, toolUseContext, canUseTool, assistantMessage, onProgress)
> ```
> `tool` 是 `Tool` 类型（`BuiltTool<D>` 的某个实例），TS 自动推断 `callInput` 的类型为 `D` 中 `call` 的第一个参数类型。如果 `tool` 是 `AgentTool`，`callInput` 精确类型是 `AgentToolInput`；如果 `tool` 是 `BriefTool`，精确类型是 `BriefToolInput`。
>
> 如果没有泛型保留，`buildTool` 返回 `BuiltTool<AnyToolDef>` → `tool.call` 的类型退化为 `(input: any, ...)` → `callInput` 是 `any` → 零类型安全。**泛型让类型流从定义点无损传播到所有调用点。**
