# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/utils.ts

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/utils.ts`
- Purpose: lightweight query-builder type utilities for aggregation validation and common-column discovery.
- Important symbols: `isNumericType`; `isStringType`; `isColumnValidForAggregation`; `getAggregationTypeRequirements`; `getCommonColumns`; re-exported `typesEqual`.
- Dependencies: `PerfettoSqlType` helpers `isQuantitativeType`/`typesEqual`, `ColumnInfo`.
- Integration role: supports form validation and schema comparisons in query-builder nodes that need to reason about allowed operations or shared columns.
- Risks: `getCommonColumns()` intersects only by column name and excluded type filters, not by full type equality across inputs despite importing `typesEqual`; aggregation rules intentionally allow `SUM`/`MIN`/`MAX` on all types, which may be looser than backend semantics.
- Study notes: numeric types include IDs, join IDs, timestamps, durations, booleans, and arg-set IDs because they delegate to `isQuantitativeType()`.
