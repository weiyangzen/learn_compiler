# Research: sources/perfetto/ui/src/components/query_flamegraph.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/query_flamegraph.ts`
- Purpose: converts SQL-defined hierarchical metrics into `FlamegraphQueryData`, including filter application, stack hiding/showing, pivot/bottom-up transforms, node property aggregation, and layout.
- Important symbols: `QueryFlamegraphMetric`, `metricsFromTableOrSubquery()`, `QueryFlamegraph`, `computeFlamegraphTree()`, `makeSqlFilter()`, `getPivotFilter()`, `computeGroupedAggExprs()`.
- Dependencies/integration: heavy use of temp Perfetto tables/indexes and `viz.flamegraph` module macros; also depends on `AsyncLimiter`, `AsyncDisposableStack`, `SharedAsyncDisposable`, `Monitor`, and the `Flamegraph` widget contract.
- Risks/study notes: filter semantics are SQL `LIKE`-based, not regex-based; large metrics are fully materialized and reindexed, so expensive sources can be costly; properties from aggregated columns are surfaced as display strings only. `Monitor` invalidation is based on identity changes of `metrics`/`state`.
