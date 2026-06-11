# Research: sources/perfetto/ui/src/components/widgets/datagrid/sql_utils.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_utils.ts`
- Purpose: shared SQL string-building helpers for datagrid filters, aliases, path matching, and aggregate expression generation.
- Key symbols: `sqlValue()`, `toAlias()`, `sqlPathMatch()`, `sqlPathsIn()/NotIn()`, `filterToSql()`, `sqlAggregateExpr()`.
- Integration: used by flat/group-by/tree SQL datasources and by tree expansion/path-selection logic.
- Risks / study notes: helper coverage is intentionally SQL-string oriented, not AST-based; `ANY` maps to `MIN`, which is pragmatic but semantically loose; percentile support assumes `PERCENTILE()` exists in the target SQL environment.
