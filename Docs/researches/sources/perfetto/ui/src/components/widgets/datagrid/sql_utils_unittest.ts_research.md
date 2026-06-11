# Research: sources/perfetto/ui/src/components/widgets/datagrid/sql_utils_unittest.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_utils_unittest.ts`
- Purpose: unit-tests SQL helper rendering for literals, aliases, path predicates, aggregate expressions, and filter SQL conversion.
- Key symbols: direct expectations for `sqlValue`, `sqlPathsIn/NotIn`, `sqlAggregateExpr`, and `filterToSql`.
- Integration: functions as regression coverage for SQL-string stability, especially around null-containing tuple paths and blob literal formatting.
- Risks / study notes: tests assert exact SQL text, so benign formatting changes will break them; there is no coverage for `toAlias()` escaping embedded quotes or for invalid/unreachable inputs.
