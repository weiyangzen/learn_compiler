# Research: sources/perfetto/ui/src/components/widgets/datagrid/sql_schema.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_schema.ts`
- Purpose: schema/resolver layer translating logical column paths into SQL expressions and JOIN plans for datagrid SQL generation.
- Key symbols: `SQLSchemaRegistry`, `SQLTableSchema`, `SQLColumnDef`, `SQLJoinDef`, `SQLExpressionDef`, `SQLSchemaResolver`, and `createSimpleSchema()`.
- Integration: every SQL datasource variant uses `SQLSchemaResolver` to resolve selected/filter/grouped paths and accumulate deduplicated joins.
- Risks / study notes: unknown leaf columns fall through to raw `${alias}.${name}`, which improves ad hoc usage but weakens strict validation; join dedup keys omit target primary key, assuming `(fromAlias, table, foreignKey, innerJoin)` uniquely determines join semantics.
