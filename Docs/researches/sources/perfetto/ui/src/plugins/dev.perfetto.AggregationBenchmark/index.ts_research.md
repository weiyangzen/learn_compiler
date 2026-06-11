# Research: sources/perfetto/ui/src/plugins/dev.perfetto.AggregationBenchmark/index.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregationBenchmark/index.ts`
- Purpose: minimal plugin wrapper that registers the benchmark tab on trace load.
- Important symbols: plugin ID `dev.perfetto.AggregationBenchmark`; `onTraceLoad` calls `ctx.selection.registerAreaSelectionTab(createBenchmarkTab(ctx))`.
- Dependencies/integration: depends only on the selection API and the tab factory.
- Risks: none beyond whatever `createBenchmarkTab` does.
- Study notes: this file is pure plugin wiring.
