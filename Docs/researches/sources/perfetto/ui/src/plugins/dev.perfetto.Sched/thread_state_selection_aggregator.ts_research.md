# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/thread_state_selection_aggregator.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/thread_state_selection_aggregator.ts`
Purpose: area-selection aggregation for thread-state tracks with lineage-aware row navigation and per-state bar charts. Important symbols: `ThreadStateSelectionAggregator`, `THREAD_STATE_SPEC`, `prepareData()`, `id_with_lineage`, and `resolveTrack()`. Dependencies/integration: unions compatible track datasets, interval-filters them, joins process/thread plus `android_cpu_cluster_mapping`, and allows selection jumping back to source track events. Risks/study notes: it unconditionally includes the Android CPU cluster module even for non-Android traces; ID rendering depends on the JSON lineage payload remaining well-formed.
