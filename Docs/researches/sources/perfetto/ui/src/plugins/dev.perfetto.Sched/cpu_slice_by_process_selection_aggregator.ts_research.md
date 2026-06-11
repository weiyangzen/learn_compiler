# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/cpu_slice_by_process_selection_aggregator.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/cpu_slice_by_process_selection_aggregator.ts`
Purpose: area-selection aggregation for CPU sched slices grouped by process. Important symbols: `CpuSliceByProcessSelectionAggregator`, `CPU_SLICE_SPEC`, `prepareData()`, lineage-aware `id_with_lineage`, and `resolveTrack()`. Dependencies/integration: uses `SourceDataset`, `UnionDatasetWithLineage`, `createIITable()`, and selection callbacks to jump from aggregate rows back to source track events. Risks/study notes: the SQL joins `process` with `USING (upid)`, so slices without a process row are dropped from this aggregation; ID cell rendering assumes valid JSON in `id_with_lineage`.
