# Research: sources/perfetto/ui/src/core/minimap_manager.ts

Source group: `group-007581-c68934eea2d9`
Grouped report: `Docs/researches/groups/group-007581-c68934eea2d9_research.md`

## `sources/perfetto/ui/src/core/minimap_manager.ts`
- Purpose: selects a minimap content provider and loads minimap rows for the full trace span.
- Important symbols/config: `MinimapManagerImpl.registerContentProvider()`, `getContentProvider()`, `load()`. Providers are priority-sorted descending.
- Dependencies/integration: uses `HighPrecisionTimeSpan` and `calculateResolution(timeSpan, 100)` before calling `provider.getData(...)`. `load_trace.ts` invokes `trace.minimap.load(...)`.
- Risks/study notes: only the highest-priority provider is used; no fallback if that provider fails or returns poor data. `rows` is overwritten wholesale.
