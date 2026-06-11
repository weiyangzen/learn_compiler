# Research: sources/perfetto/ui/src/plugins/com.android.MemoryViz/index.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.MemoryViz/index.ts`
Purpose: Android memory visualization plugin that adds background reclaim/LMK tracks on load and can generate pinned memory-breakdown counters over a selected window. Important symbols: `isAndroidTrace`, track creators for kswapd/direct reclaim/memcg reclaim/LMK, on-demand `visualizeMemory` command, reusable `createTrack`, interval SQL builder `getSqlSource`, `BreakdownTracks` usage. Dependencies: stdlib modules `intervals.overlap`, `slices.with_context`, `android.memory.lmk`, later `intervals.intersect` and `android.memory.memory_breakdown`; `SliceTrack`, `CounterTrack`, `BreakdownTracks`, `createPerfettoTable`, workspace/group APIs. Integration role: precomputes or materializes several derived tables/tracks to expose reclaim pressure and OOM-bucketed memory composition. Risks/study notes: multiple features depend on Android-specific tables/modules and process naming; `getSqlSource` appends `AND ...` clauses assuming a non-empty `WHERE` from callers, so the helper is context-sensitive; sort ordering sometimes uses negative peak values as a UI ordering hack.
