# Research: sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/tree.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/tree.ts`
- Purpose: implements id/parent-id tree datagrid mode by materializing a base table with child-count metadata, then traversing it recursively with expansion state.
- Key symbols: `SQLDataSourceTree`, `useTreeTable()`, `createTreeTable()`, `buildTreeQuery()`, and `buildExpansionExpr()`.
- Integration: consumes `TreeModel`, uses `SQLSchemaResolver` for column/join/filter resolution, and relies on `createPerfettoTable` plus recursive CTE ordering by sibling-local ranks.
- Risks / study notes: tree summaries are intentionally unsupported; expansion state is serialized from `ReadonlySet<bigint>` for cache keys; sorting is applied within siblings only, then preserved hierarchically via generated `__sort_path`.
