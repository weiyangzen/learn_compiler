# Research: sources/perfetto/ui/src/plugins/dev.perfetto.AggregationBenchmark/benchmark.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.AggregationBenchmark/benchmark.ts`
- Purpose: benchmarks alternative SQL aggregation/query-lineage strategies over selected slice-like tracks.
- Important symbols: `ApproachType` enumerates `uri_string`, `track_index`, `groupid`, `no_lineage`; `BenchmarkResult` captures build/execute timing and row count; `SLICELIKE_SPEC` is the dataset schema gate; `buildUnionQuery` chunks large unions into CTEs; `runBenchmarks` repeats approaches three times in randomized order and averages results.
- Dependencies/integration: depends on `Track.renderer.getDataset()`, `SourceDataset`, `UnionDataset`, engine queries, and `performance.now()`. Intended for the UI tab in `benchmark_tab.ts`.
- Behavior: `groupTracksBySource` groups compatible tracks by dataset `src` and optional partition column; each benchmark constructs a different SQL union strategy and measures `SELECT COUNT(*)` over the result.
- Risks: benchmark only counts rows, so it measures parser/planner/scan overhead for a trivial aggregation rather than downstream consumer cost; `groupid` path assumes partition columns are numeric (`NUM`); source grouping key is only `dataset.src`, so datasets sharing SQL text but differing semantics outside `filter.col` may collapse together.
- Study notes: `buildUnionQuery` exists specifically to avoid parser stress from extremely large `UNION ALL` chains.
