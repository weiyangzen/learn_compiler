# Research: sources/perfetto/ui/src/plugins/com.android.AndroidStartup/optimizations.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidStartup/optimizations.ts`
- Purpose: builds optional startup optimization/status tracks, including per-startup class-loading child tracks and a synthesized compilation-state summary.
- Key symbols: `optimizationsTrack()`, `_startup_compilation_state` SQL functions, `_startup_optimization_slices`, `classLoadingTrack()`.
- Dependencies: `android.startup.startups` module, `SliceTrack`, `SourceDataset`, `DebugSliceTrackDetailsPanel`.
- Integration role: augments startup analysis with compilation/class-loading evidence tied to startup ids and packages.
- Risks/study notes: class-loading child tracks filter on column `id` even though query selects `slice_id as id` and does not visibly select `startup_id`, so correctness depends on `android_class_loading_for_startup` exposing rows whose `slice_id` equals startup id or on some hidden assumption; this is a good file to verify against actual schema.
