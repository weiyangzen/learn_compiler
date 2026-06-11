# Research: sources/perfetto/ui/src/components/widgets/charts/histogram_loader.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/histogram_loader.ts`
- Purpose: histogram computation utilities plus in-memory and SQL-backed loaders.
- Important symbols/config: `computeHistogram()` handles null/non-numeric counts, fixed bucket size/count or Terrell-Scott auto-binning, integer snapping, and same-value edge cases. `InMemoryHistogramLoader` caches by JSON config. `SQLHistogramLoader` delegates bucketing to `ChartSource` histogram mode.
- Dependencies: `ChartSource`/`SQLChartLoader`, `rangeFilters`, TP query iteration.
- Integration role: canonical histogram data source layer for UI widgets.
- Risks: SQL loader does not compute `nullCount`/`nonNumericCount`; those remain zero. `SQLHistogramLoader.buildQueryConfig()` accepts `maxValue` in config but does not pass it into `QueryConfig`, so upper-bound pinning is not implemented here. In-memory filtering excludes values outside `[min,max]`, while SQL fixed-bucket mode clamps out-of-range values into edge buckets; semantics differ.
- Study notes: `extraCacheKey()` adds `integer` because it affects client-side bucket boundary reconstruction even when SQL is unchanged.
