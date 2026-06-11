# Research: sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/slice_selection_aggregator.ts

Source group: `group-007602-821e758b5989`
Grouped report: `Docs/researches/groups/group-007602-821e758b5989_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.TraceProcessorTrack/slice_selection_aggregator.ts`
- Purpose: area-selection aggregation over slice-like datasets, preserving lineage back to original tracks for clickable IDs.
- Important symbols: `SliceSelectionAggregator`, schema probes `SLICE_WITH_PARENT_SPEC` / `SLICELIKE_SPEC`, `UnionDatasetWithLineage`, `id_with_lineage` JSON payload, `resolveTrack`.
- Dependencies: `SourceDataset`, `UnionDatasetWithLineage`, `createIITable`, `createPerfettoTable`, Mithril `Anchor`.
- Integration role: contributes a “Slices” aggregation tab that can summarize mixed slice datasets and jump back to source events.
- Risks: group-offset handling for slicelike datasets assumes a simple `sliceGroupCount` of `1` when slice datasets exist, which is subtle and worth verifying against `UnionDatasetWithLineage` semantics. `offsetQuery` does string replacement on `__groupid`, which is fragile if the token appears elsewhere.
