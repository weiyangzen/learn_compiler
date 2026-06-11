# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/utils_unittest.ts

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/utils_unittest.ts`
- Purpose: tests aggregation/type helper behavior.
- Important symbols/configuration: uses `PerfettoSqlTypes` fixtures and ad hoc ID/JOINID type objects; covers `isNumericType`, `isStringType`, `isColumnValidForAggregation`, `getAggregationTypeRequirements`.
- Dependencies: utility exports and Perfetto SQL type definitions.
- Integration role: captures the current type-policy contract used by aggregation UIs.
- Risks/gaps: no coverage for `getCommonColumns()` or the `typesEqual` re-export, so column-intersection behavior is currently unpinned by tests.
- Study notes: tests document that numeric-only aggregate ops are `MEAN`/`MEDIAN`/`PERCENTILE`/`DURATION_WEIGHTED_MEAN`, while `GLOB` is string-only and `COUNT(*)` requires no specific column.
