# Research: sources/perfetto/ui/src/components/details/slice_details.ts

Source group: `group-007575-ea1e9bd5ffa9`
Grouped report: `Docs/researches/groups/group-007575-ea1e9bd5ffa9_research.md`

## `sources/perfetto/ui/src/components/details/slice_details.ts`
Renders rich slice-detail content and supports distribution views over matching slice names. Important exports include distribution helpers (`sliceDistributionCellRenderers()`, `findSliceTrackDataset()`, `findWholeTraceSliceDataset()`, `sliceDistributionConfig()`), plus `renderDetails()` for the main UI tree. Integration spans datasets, tracks, SQL refs, duration/timestamp widgets, and distribution panels; risks are dataset-schema assumptions and scope-dependent behavior hidden behind popup menu actions.
