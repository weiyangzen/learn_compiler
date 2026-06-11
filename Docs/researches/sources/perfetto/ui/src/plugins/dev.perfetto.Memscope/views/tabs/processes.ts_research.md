# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/tabs/processes.ts

Source group: `group-007599-3c58fd4011f4`
Grouped report: `Docs/researches/groups/group-007599-3c58fd4011f4_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Memscope/views/tabs/processes.ts`
Purpose: implement the most complex Memscope tab: grouped/drilldown process memory charts, per-process latest-memory table, filters, and heap-profile launch actions. Important symbols include chart builders (`buildCategoryTimeSeries`, `buildOomScoreTimeSeries`, drilldown helpers), `buildLatestProcessMemory()`, `ProcessesTab`, and nested `ProcessTable`. Dependencies are extensive: line charts, grid/menu/button/radio/text-input widgets, category/process-data modules, `LiveSession`, and `ColorChip`/`Billboard`. Integration role: turns raw snapshot maps into aggregated series by category or OOM bucket, plus actionable process rows that can start `ProfileSession`s. Risks/study notes: category grouping reverses category name back to `CategoryId` via linear search, so uniqueness of display names is assumed. `showDebuggableOnly` logic still shows all processes on `userdebug` builds because profiling restrictions are relaxed there. Table sorting/filtering is entirely client-side over reconstructed latest samples, and shared-page overcounting is explicitly called out in subtitles.
