# Research: sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/rollup_tree.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/sql_data_source/rollup_tree.ts`
- Purpose: builds and queries a materialized SQL rollup table for hierarchical pivot/tree display using UNION ALL rollups plus recursive traversal.
- Key symbols: `SQLDataSourceRollupTree`, `useRollupTable()`, `createRollupTable()`, `buildTreeQuery()`, `buildPathCondition()`, and `sqlLiteral()`.
- Integration: depends on `createPerfettoTable`, `SQLSchemaResolver`, shared filter/aggregate helpers, and `GroupPath` expansion state from datagrid model.
- Risks / study notes: SQL is assembled by string concatenation, so correctness depends on `sqlLiteral()`/`toAlias()` escaping; rollup tables are rebuilt from source query/grouping/aggregate config and may be expensive on large inputs; path matching is value-based and carefully handles null/blob cases, which is a key semantic difference from ID-tree mode.
