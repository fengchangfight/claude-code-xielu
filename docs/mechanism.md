## 2026-06-16 — 省 Token 机制搜索方法

### 有效搜索模式

1. **关键词组合搜索**：`compact`, `snip`, `truncat`, `token`, `budget`, `withhold`, `collapse`, `summariz`, `cache`, `compress` 覆盖了所有省 token 机制

2. **API 层搜索**：在 `src/services/api/claude.ts` 中搜索 `cache_control`, `cache_edits`, `cache_reference`, `skipCacheWrite` 可定位所有 prompt 缓存相关逻辑

3. **压缩目录全量扫描**：`src/services/compact/` 下共 11 个文件，各司其职（完整压缩、部分压缩、自动压缩、SM 压缩、microcompact、API 端清理等）

4. **feature flag 搜索**：`HISTORY_SNIP`, `CONTEXT_COLLAPSE`, `CACHED_MICROCOMPACT`, `REACTIVE_COMPACT`, `FORK_SUBAGENT` 都是 ant-only 省 token feature，用 `feature('XXX')` 做死码消除

5. **跨文件追踪 ContentReplacementState**：从 `toolResultStorage.ts:390` 的定义出发，grep `contentReplacement` 可追踪到 query.ts、Tool.ts、forkedAgent.ts、sessionStorage.ts、sessionRestore.ts 等所有消费点

### 工具使用模式

- **多 agent 并行搜索**：将搜索分为两个 agent（一个搜 API 层 + 工具层，一个搜压缩层 + 全局关键词），覆盖不同关注面
- **先读已有文档**：`docs/codereading.md` 已记录了 queryLoop 中的 compact/snip/budget 相关流程，作为搜索起点
