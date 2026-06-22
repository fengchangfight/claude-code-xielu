# Investigation Techniques & Mechanisms

## 2026-06-17: Memory System Exploration

### File Discovery Patterns

- Glob `**/*memory*` and `**/*memory*/**` — catches both memory-named files and memory subdirectories
- Follow up with `**/memdir/**` for the core memory subsystem
- Cross-reference with `**/extractMemories/**`, `**/SessionMemory/**`, `**/teamMemorySync/**`

### Key Source Files

| File | Role |
|------|------|
| `src/memdir/memoryTypes.ts` | Type taxonomy, prompt text blocks |
| `src/memdir/memdir.ts` | `loadMemoryPrompt()`, `buildMemoryLines()`, entrypoint truncation |
| `src/memdir/findRelevantMemories.ts` | Sonnet-based memory selector |
| `src/memdir/memoryScan.ts` | Directory scanning + manifest formatting |
| `src/memdir/memoryAge.ts` | Staleness calculations |
| `src/memdir/paths.ts` | Auto-memory path resolution |
| `src/services/extractMemories/extractMemories.ts` | Background extraction agent |
| `src/services/teamMemorySync/index.ts` | Team memory bidirectional sync |
| `src/services/teamMemorySync/secretScanner.ts` | Credential detection |
| `src/services/SessionMemory/sessionMemory.ts` | Session-level memory |
| `src/utils/memoryFileDetection.ts` | Path classification (auto-managed vs user-managed) |

### Grep Patterns

- Search for `feature(` calls to find gating conditions: `grep "feature\(.*[Mm]em" src/`
- Find memory path utilities: `grep "getAutoMemPath\|isAutoMemPath\|memoryDir" src/`
- Track system prompt injection: `grep "loadMemoryPrompt\|buildMemoryLines" src/`

### Design Investigation Approach

1. Start at `memdir.ts` → `loadMemoryPrompt()` for the top-level dispatch
2. Follow `paths.ts` for storage location logic
3. Trace `extractMemories.ts` for background extraction flow
4. Cross-check `findRelevantMemories.ts` for recall mechanism
5. Review `teamMemorySync/` for multi-user collaboration layer
