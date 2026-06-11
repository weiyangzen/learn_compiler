# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/cpu_slice_selection_aggregator.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/cpu_slice_selection_aggregator.ts`
Purpose: area-selection aggregation for CPU sched slices grouped by thread. Important symbols: `CpuSliceSelectionAggregator`, `CPU_SLICE_SPEC`, `prepareData()`, and lineage-backed row navigation. Dependencies/integration: same lineage/II-table pattern as the process aggregator, but the SQL also exposes `thread_name`, `tid`, and `ucpu`. Risks/study notes: navigation depends on dataset lineage staying stable across unioned track datasets; JSON parsing in the ID renderer is unchecked.
