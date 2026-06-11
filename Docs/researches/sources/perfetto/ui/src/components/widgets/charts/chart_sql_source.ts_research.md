# Research: sources/perfetto/ui/src/components/widgets/charts/chart_sql_source.ts

Source group: `group-007577-ae72a697bd8e`
Grouped report: `Docs/researches/groups/group-007577-ae72a697bd8e_research.md`

## `sources/perfetto/ui/src/components/widgets/charts/chart_sql_source.ts`
- Purpose: generic SQL query builder and loader base for chart widgets, supporting aggregated, points, and histogram query modes.
- Important symbols/config: `ChartSource`, discriminated `QueryConfig` union, `SQLChartLoader<TConfig,TData>`, filter helpers `inFilter/rangeFilters`, and `chartFilterToSql()` NULL-aware IN/NOT IN handling.
- Dependencies: `QuerySlot`, `filterToSql`, `sqlAggregateExpr`, `validateColumnName`, `Filter`, `Engine`.
- Integration role: foundational abstraction for nearly all SQL-backed chart loaders in this subset; it standardizes aliasing (`_dim`, `_value`, `_series`), caching, and SQL generation.
- Risks: query strings are composed by interpolation; safety depends on validated column names plus trusted base SQL/filter serialization. `buildTopNWithOther()` collapses leftovers by first dimension only and uses `SUM()` on measure aliases, which assumes additive semantics are acceptable. `buildStrideSampledPoints()` samples by row stride, not importance-preserving downsampling.
- Study notes: scalar aggregation with zero dimensions is supported. COUNT is special-cased as `COUNT(*)`, unlike other aggregations. Histogram mode supports caller-specified bucket size/min boundary to keep UI bucket edges stable.
