# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/index.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/index.ts`
Purpose: main scheduler plugin entrypoint; registers sched/thread-state tracks, summary tracks, area aggregations, search, minimap content, overlays, and commands. Important symbols: `SchedPlugin`, feature flag `threadStateByCpuFlag`, `onTraceLoad()`, `addCpuSliceTracks()`, `addThreadStateTracks()`, `addMinimapProvider()`, and `addSchedulingSummaryTracks()`. Dependencies/integration: depends on ProcessThreadGroups and Thread plugins, many track/aggregator helpers, trace-processor SQL modules, and the app’s command/search/selection/workspace APIs. Risks/study notes: search provider can build `utid IN ()` when no matches are found; minimap generation creates `__minimap_sched_intervals` imperatively on the engine and repeats per refresh; CPU cluster labeling is Android-module-dependent but used opportunistically.
