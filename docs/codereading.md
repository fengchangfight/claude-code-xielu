# Code Reading Notes

## 2026-06-17: Memory System Deep Dive

### Memory Types Taxonomy (`src/memdir/memoryTypes.ts`)

- Four-type closed taxonomy: `user`, `feedback`, `project`, `reference`
- Explicit "What NOT to save" list: code patterns, architecture, git history, file structure — anything derivable from current project state
- Two prompt variants: `TYPES_SECTION_COMBINED` (private+team, with `<scope>` tags) and `TYPES_SECTION_INDIVIDUAL` (single directory, no scope tags)
- `feedback` type has structured body convention: rule → **Why:** → **How to apply:** (prompt-level only, no code enforcement)
- `project` type mandates absolute date conversion ("Thursday" → "2026-03-05")

### Storage Architecture: INDEX + Topic Files

- Two-layer model: `MEMORY.md` as lightweight index, individual `.md` files per memory topic
- Write order: topic file first → MEMORY.md pointer second (prevents dangling index entries)
- Write isolation: main agent writes → crushes orphan topic files (Auto Dream rebuilds index periodically)
- `skipIndex` flag (`tengu_moth_copse`): skips MEMORY.md pointer step — reduces token burn from mechanical index updates
- MEMORY.md capped at 200 lines / 25KB bytes

### Memory Scanning & Relevance (`src/memdir/memoryScan.ts`, `findRelevantMemories.ts`)

- `scanMemoryFiles`: recursive scan, parses frontmatter, sorts newest-first, capped at 200 files
- `findRelevantMemories`: Sonnet-based selector picks up to 5 relevant memories per query
- MEMORY.md excluded from selection (already in system prompt, always loaded)
- `alreadySurfaced` set: filters out paths shown in prior turns, prevents re-picking
- Recent tools filter: don't select reference docs for actively-used tools, but DO select warnings/gotchas

### Auto-Extraction (`src/services/extractMemories/extractMemories.ts`)

- Runs post-sampling hook at end of each query loop via `handleStopHooks`
- Mutual exclusion with main agent writes: `hasMemoryWritesSince()` detects direct writes, extraction skips
- Uses `runForkedAgent` (fork of main conversation, shares prompt cache)
- `maxTurns: 5` hard cap — empirically determined
- Coalescing: if extraction in progress, stash latest context for trailing run (only latest matters)
- Token/tool-call threshold gating: `tengu_passport_quail` feature flag, `tengu_bramble_lintel` turn interval

### Memory Age / Staleness (`src/memdir/memoryAge.ts`)

- >1 day: injects `<system-reminder>` staleness warning
- Human-readable ages ("3 days ago") instead of ISO timestamps — models are poor at date arithmetic
- Passive freshness warning, not active expiry
- Rationale: memory value doesn't decay linearly; stale info still has historical reference value
- Verification guidance: "trust what you observe now, update/remove stale memory"

### Team Memory Sync (`src/services/teamMemorySync/`)

- Bidirectional sync: pull (server→local) + push (local→server) with optimistic locking
- Asymmetric conflict model: pull = server wins; push = local wins (lesser evil — local user just did work, can't silently discard)
- Delta upload: only push keys whose local sha256 differs from known server checksums
- Conflict resolution: 412 → probe GET ?view=hashes → recompute delta → retry (max 2 conflict retries)
- Server learns entry-count cap dynamically from structured 413 response
- Batch splitting: greedy bin-packing under 200KB PUT body limit

### Secret Scanning (`src/services/teamMemorySync/secretScanner.ts`)

- Client-side scanning before team memory upload (PSR M22174)
- Curated gitleaks rules: GCP, AWS, GitHub, OpenAI, Anthropic, Slack, Stripe, private keys, etc.
- Secrets detected → file skipped (not uploaded), user warned
- Secret values never logged — only rule ID and label
- Anthropic API key prefix assembled at runtime via `.join()` to avoid byte-match in external bundle

### Session Memory (`src/services/SessionMemory/sessionMemory.ts`)

- Session-level markdown file maintained by forked agent
- Dual threshold trigger: token growth + tool call count
- Feature-gated (`tengu_session_memory`), gated on auto-compact being enabled
- Remote configurable: `minimumMessageTokensToInit`, `minimumTokensBetweenUpdate`, `toolCallsBetweenUpdates`

### Memory Prompt Construction (`src/memdir/memdir.ts`)

- `loadMemoryPrompt()`: entry point, dispatches based on feature flags
- KAIROS mode: assistant daily-log append-only pattern (nightly Auto Dream distills)
- TEAMMEM mode: combined prompt for personal + team directories
- `ensureMemoryDirExists()`: pre-creates dirs so model doesn't burn turns on mkdir
- `buildSearchingPastContextSection()`: teaches model to grep memory + transcripts, gated on `tengu_coral_fern`

### Path Resolution (`src/memdir/paths.ts`)

- Auto-memory path: `<base>/projects/<sanitized-git-root>/memory/`
- Resolution order: env override → settings.json → computed
- Memoized per `getProjectRoot()`
- Security: path traversal prevention, rejects root/near-root/UNC paths, no projectSettings for autoMemoryDirectory

### Feature Flags (memdir-related)

| Flag | Purpose |
|------|---------|
| `tengu_moth_copse` | Skip MEMORY.md index step |
| `tengu_passport_quail` | Extract memories gate |
| `tengu_bramble_lintel` | Turns between extractions |
| `tengu_slate_thimble` | Extract in non-interactive sessions |
| `tengu_coral_fern` | "Searching past context" prompt section |
| `KAIROS` | Assistant daily-log append-only mode |
| `TEAMMEM` | Team memory sync |
| `tengu_herring_clock` | Team memory cohort tracking |
| `tengu_session_memory` | Session memory feature |
| `MEMORY_SHAPE_TELEMETRY` | Recall selection shape analytics |
