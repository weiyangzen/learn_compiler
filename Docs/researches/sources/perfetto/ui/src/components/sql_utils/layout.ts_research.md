# Research: sources/perfetto/ui/src/components/sql_utils/layout.ts

Source group: `group-007576-25e6b7ae6559`
Grouped report: `Docs/researches/groups/group-007576-25e6b7ae6559_research.md`

## `sources/perfetto/ui/src/components/sql_utils/layout.ts`
- Purpose: SQL string generator for adding `internal_layout(...) OVER (...) AS depth` to a source query.
- Important symbols: `GenerateSqlArgs`, `generateSqlWithInternalLayout()`.
- Dependencies/integration: designed for tracks/tables that need Perfetto’s internal slice layout window function.
- Risks/study notes: all SQL fragments are interpolated raw; caller must provide valid/escaped expressions, partition clause, and ordering.
