# Research: sources/perfetto/ui/src/components/widgets/sql/table/query_builder.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/query_builder.ts`
- Purpose: turns independent `SqlColumn`, filter, group-by, and order-by definitions into a single SQL statement while deduplicating logically identical joins.
- Important symbols: `NormalisedSqlColumn` and `NormalisedSourceTable` canonicalize table columns, expressions, and joins; `normalisedSqlColumnsEqual` compares structure plus expression output with placeholder substitution; `QueryBuilder.normalise` reuses joins when table name, join kind, and normalized constraints match; `printReference` and `printJoin` generate aliased SQL.
- Dependencies/integration: consumes `Filter`, `SqlColumn`, `SqlExpression`, and `ColumnOrderClause`; `buildSqlQuery` is the central helper later used by table state/rendering code.
- Risks/study notes: plain string columns failing `/^[A-Za-z0-9_]*$/` are treated as raw expressions and emitted without table prefix; expression equality depends on exact string output from `op`; output SQL is whitespace-heavy template text, so tests normalize spacing.
