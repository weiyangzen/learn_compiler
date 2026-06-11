# Research: sources/perfetto/ui/src/plugins/com.example.Tracks/index.ts

Source group: `group-007587-aad8ac484feb`
Grouped report: `Docs/researches/groups/group-007587-aad8ac484feb_research.md`

## `sources/perfetto/ui/src/plugins/com.example.Tracks/index.ts`
Purpose: large example suite for creating slice tracks, counter tracks, workspace groups, help text, incomplete slices, and materialized data tables. Key symbols: `createDummyData()`, `addBasicSliceTrack()`, `addFilteredSliceTrack()`, custom colorizers, `addNestedTrackGroup()`, `addIncompleteSlicesTrack()`, and `addCounterTracks()`. Dependencies/integration: exercises `SliceTrack`, `CounterTrack`, `TrackNode`, `SourceDataset`, `getColorForSlice`, `makeColorScheme`, and SQL table creation on the trace engine. Risks/study notes: mutates trace-processor state heavily with demo tables; useful as API reference, not as production architecture.
