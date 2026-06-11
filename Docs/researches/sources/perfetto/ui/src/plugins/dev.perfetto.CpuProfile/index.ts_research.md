# Research: sources/perfetto/ui/src/plugins/dev.perfetto.CpuProfile/index.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.CpuProfile/index.ts`
- Purpose: CPU profile plugin that discovers per-thread CPU stack sample data, registers tracks, exposes an area-selection flamegraph tab, and auto-selects a sample-bearing track on trace ready.
- Important symbols: `CPU_PROFILE_TRACK_KIND`; zod-backed `CPU_PROFILE_PLUGIN_STATE_SCHEMA`; `createAreaSelectionTab`; `computeCpuProfileFlamegraph`; helper `selectCpuProfileCallsite`.
- Dependencies/integration: depends on `ProcessThreadGroupsPlugin`, `createCpuProfileTrack`, `metricsFromTableOrSubquery`, `FlamegraphPanel`, selection APIs, `Store`, and engine tables `cpu_profile_stack_sample`, `thread`.
- Behavior: each discovered `utid` gets a track under its process/thread group; area selections over those tracks produce a flamegraph aggregated over the selected time window and chosen UTIDs.
- Risks: `computeCpuProfileFlamegraph` interpolates selected UTIDs and timestamps directly into SQL; if selection includes many tracks, `IN (...)` can grow large; `selectCpuProfileCallsite` forces an initial area selection, which may be surprising UX.
- Study notes: plugin keeps separate persisted flamegraph state for area-selection view and per-track details panels.
