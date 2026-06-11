# Research: sources/perfetto/ui/src/components/widgets/sql/table/sql_column.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/sql_column.ts`
- Purpose: core representation and identity logic for SQL columns, expressions, and join-derived columns.
- Important symbols: `SqlColumn` union, `SqlExpression`, `SourceTable`, `sqlColumnId`, `isSqlColumnEqual`, and `ColumnOrderClause`.
- Dependencies/integration: `sqlColumnId` is the stable identity used across query building, selected-column tracking, sorting, alias generation, and tests; relies on `arrayEquals` to detect the single-`id` join shorthand.
- Risks/study notes: identity is string-based, so collisions are possible if custom `id` fields overlap or expression-generated strings are ambiguous; `sqlColumnId` intentionally simplifies `joinOn: {id: ...}` cases, making IDs more readable but also encoding semantics into string formatting.
