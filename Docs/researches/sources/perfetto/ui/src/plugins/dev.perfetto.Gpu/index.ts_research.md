# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Gpu/index.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Gpu/index.ts`
- Purpose: GPU plugin that discovers GPU frequency, counter, and slice tracks, groups them under the standard GPU workspace section, and handles multi-GPU/multi-machine naming and ordering.
- Important symbols:
  `GpuFreqTrack`, `GPU_COUNTER_SCHEMAS`, `GPU_SLICE_SCHEMAS`, `SUMMARY_GROUP_SORT_BASE`;
  methods `addGpuFreq`, `addCounters`, `addSlices`, `getGroupByName`, `addToGpuGroup`.
- Dependencies: `Gpu` helper, `StandardGroupsPlugin`, `TraceProcessorTrackPlugin`, TP counter/slice track renderers, `createPerfettoTable`.
- Integration role: central organizer for trace-processor GPU-derived tracks with nuanced grouping and sort-order policy.
- Risks:
  many URI/group keys are synthesized from names; collisions or awkward characters are possible.
  grouping logic is schema-driven and manual, so new TP track types require code updates in schema arrays.
  custom counter group behavior only applies to schema type `gpu_counter`.
- Study notes: comments clearly document ordering invariants; frequency tracks are special-cased to convert kHz to Hz; slice discovery precomputes `__gpu_tracks_to_create` for grouped layout.
