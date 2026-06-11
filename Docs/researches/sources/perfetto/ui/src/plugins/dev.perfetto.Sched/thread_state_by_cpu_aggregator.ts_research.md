# Research: sources/perfetto/ui/src/plugins/dev.perfetto.Sched/thread_state_by_cpu_aggregator.ts

Source group: `group-007601-9c02476f63ee`
Grouped report: `Docs/researches/groups/group-007601-9c02476f63ee_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.Sched/thread_state_by_cpu_aggregator.ts`
Purpose: area-selection aggregation tab that breaks thread-state time down by CPU and state, with bar-chart summaries. Important symbols: `ThreadStateByCpuAggregator`, `probe()`, `prepareData()`, and `colorForThreadState()`. Dependencies/integration: uses `selectTracksAndGetDataset()` instead of explicit union lineage, creates an II table, and returns `barChartData` for visualization plus a table for pivoting. Risks/study notes: unlike the lineage-based aggregators, it does not provide per-row jump-back links to source track events.
