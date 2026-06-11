# Research: sources/perfetto/ui/src/plugins/dev.perfetto.CpuProfile/profiling_track.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.CpuProfile/profiling_track.ts`
- Purpose: generic factory for profiling sample tracks and their flamegraph-backed details panels.
- Important symbols: `ProfilingTrackConfig` defines required dataset/query/module/label hooks; `createProfilingTrack` builds a `SliceTrack`; `renderProfilingDetailsPanel` wraps `FlamegraphPanel` in `DetailsShell` and `FlamegraphProfile`.
- Dependencies/integration: uses `SliceTrack.create`, `metricsFromTableOrSubquery`, `getColorForSample`, `Flamegraph`, `FLAMEGRAPH_STATE_SCHEMA`, `Timestamp`, and the provided `SourceDataset`.
- Behavior: each clicked sample opens a flamegraph based on `config.callsiteQuery(ts)`; if no persisted flamegraph state exists, it creates and stores a default state once.
- Risks: SQL snippets come from config callbacks and are interpolated directly into the details query; details panel `serialization.state` is explicitly `undefined`, relying on newer plugin-level persistence instead.
- Study notes: this is an abstraction point for multiple profiling modalities, not just CPU profiles.
