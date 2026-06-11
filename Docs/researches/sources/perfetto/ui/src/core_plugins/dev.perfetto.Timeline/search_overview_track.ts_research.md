# Research: sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/search_overview_track.ts

Source group: `group-007583-a6af9c419db0`
Grouped report: `Docs/researches/groups/group-007583-a6af9c419db0_research.md`

## `sources/perfetto/ui/src/core_plugins/dev.perfetto.Timeline/search_overview_track.ts`
- Purpose: overlays compact search-hit density markers on the timeline.
- Important symbols/config: `SearchSummary` typed arrays, lazy `initialize()` creating helper virtual tables, `update()` SQL pipeline, `maybeUpdate()` cache keys (`previousResolution`, `previousSpan`, `previousSearchGeneration`), and final highlight rendering.
- Dependencies/integration: uses `TraceImpl.engine`, `createVirtualTable`, `escapeSearchQuery`, resolution calculation, search manager state, and `AsyncLimiter` to serialize updates.
- Risks/study notes: it drops/recreates `search_summary_window` on every refresh, explicitly called out as a hack. If no `utid` matches, `utids.join(',')` can produce an empty `IN ()` clause depending on SQL engine tolerance. Rendering ignores `count` intensity and paints all summary bins with a flat highlight color.
