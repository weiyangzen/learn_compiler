# Research: sources/perfetto/ui/src/plugins/com.android.InputEvents/index.ts

Source group: `group-007586-ca45433a9824`
Grouped report: `Docs/researches/groups/group-007586-ca45433a9824_research.md`

## `sources/perfetto/ui/src/plugins/com.android.InputEvents/index.ts`
Purpose: Android input-event plugin that adds an “Input Events” slice track and an overlap-visualization command over the selected/visible window. Important symbols: plugin `id`/dependency on `StandardGroupsPlugin`, `visualizeOverlaps`, `createRootTrack/createProcessTrack/createChannelTrack`, SQL builders `getOverlapSqlSource` and `getEventsSubquery`. Dependencies: Perfetto stdlib modules `android.input` and `intervals.overlap`, `SliceTrack`, `CounterTrack`, `SourceDataset`, workspace `TrackNode`, selection-window utility, query decoders. Integration role: registers one persistent summary track when matching input slices exist, and on demand materializes pinned overlap counters grouped by process and channel. Risks/study notes: SQL interpolates channel names directly into quoted clauses, so correctness assumes trace-derived strings are safe; overlap visualization only covers events intersecting the chosen window and clamps durations to that window.
