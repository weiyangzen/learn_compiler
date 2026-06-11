# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Frames/frame_selection_aggregator.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Frames/frame_selection_aggregator.ts`
- Purpose: area-selection aggregator for actual-frame slice tracks, summarizing jank types and durations.
- Important symbols:
  exported track kind `ACTUAL_FRAMES_SLICE_TRACK_KIND`;
  `FrameSelectionAggregator` with `probe`, `getTabName`, `getColumnDefinitions`.
- Dependencies: aggregation adapter helpers `selectTracksAndGetDataset`, `createIITable`, query-result schema constants.
- Integration role: enables a `Frames` aggregation tab over selected actual-frame tracks.
- Risks:
  only tracks tagged with the custom kind participate; experimental actual-frames track omits that kind in `Frames/index.ts`.
  materialized table name is fixed (`frame_aggregation`), so concurrent/overlapping use assumes engine/session isolation.
- Study notes: aggregation uses `createIITable` to window the dataset to the selected interval before summarizing `jank_type` and `dur`.
