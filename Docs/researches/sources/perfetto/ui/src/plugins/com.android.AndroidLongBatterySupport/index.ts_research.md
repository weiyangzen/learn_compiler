# Research: sources/perfetto/ui/src/plugins/com.android.AndroidLongBatterySupport/index.ts

Source group: `group-007585-34ceb03523c5`
Grouped report: `Docs/researches/groups/group-007585-34ceb03523c5_research.md`

## `sources/perfetto/ui/src/plugins/com.android.AndroidLongBatterySupport/index.ts`
- Purpose: utility/support plugin for long-battery-oriented plugins, providing grouping, materialized slice/counter track helpers, and feature detection.
- Key symbols: `groups`, `getOrCreateGroup()`, `addSliceTrack()`, `addCounterTrack()`, `features()`, `findFeatures()`.
- Dependencies: `StandardGroupsPlugin` dependency, `SliceTrack.createMaterialized`, `CounterTrack.createMaterialized`, `TrackNode`, `Engine`, `SourceDataset`.
- Integration role: shared infrastructure layer for plugins like long battery tracing, Bluetooth, contained traces, and Day Explorer.
- Risks/study notes: feature detection is cached per plugin instance; feature heuristics are table/name based and may miss variant schemas; `findFeatures()` swallows google3 module include failures intentionally.
