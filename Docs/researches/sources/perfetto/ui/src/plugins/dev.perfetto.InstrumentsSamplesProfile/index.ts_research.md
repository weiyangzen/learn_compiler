# Research: sources/perfetto/ui/src/plugins/dev.perfetto.InstrumentsSamplesProfile/index.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.InstrumentsSamplesProfile/index.ts`
- Purpose: plugin for Apple Instruments samples, creating per-process and per-thread profiling tracks plus an area-selection flamegraph tab.
- Important symbols:
  `INSTRUMENTS_SAMPLES_PROFILE_TRACK_KIND`;
  plugin state schema for flamegraph state;
  `createProcessInstrumentsSamplesProfileTrack`, `createThreadInstrumentsSamplesProfileTrack`, `selectInstrumentsSample`.
- Dependencies: `ProcessThreadGroupsPlugin`, `CpuProfilePlugin`’s `createProfilingTrack`, `metricsFromTableOrSubquery`, `FlamegraphPanel`, `SourceDataset`.
- Integration role: imports Instruments callsite samples into the same profiling/flamegraph UX model used elsewhere in Perfetto.
- Risks:
  area-selection query interpolates selection bounds and track IDs directly.
  both process and thread tracks share one plugin-level details-panel flamegraph state, so panel state is global across tracks.
  `selectInstrumentsSample` auto-selects the latest process profile on trace ready.
- Study notes: process tracks query `instruments_sample JOIN thread` to filter by `upid`; thread tracks filter directly by `utid`; area selection merges both process-level and thread-level selected tracks into one flamegraph.
