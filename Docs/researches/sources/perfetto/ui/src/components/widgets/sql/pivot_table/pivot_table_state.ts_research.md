# Research: sources/perfetto/ui/src/components/widgets/sql/pivot_table/pivot_table_state.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/pivot_table/pivot_table_state.ts`
- Purpose: state manager for client-side pivot-table queries, sort order, column movement, filters, and async reloads.
- Key symbols: `PivotTableState`, `SortOrder`, `reload()`, `buildQuery()`, `loadData()`, `pivotSqliteAlias()`, `aggregationSqliteAlias()`.
- Integration: observes shared `Filters`, emits SQL through `buildSqlQuery()`, fetches rows from trace engine, and reconstructs a `PivotTreeNode` tree while preserving old expansion state.
- Risks / study notes: reload reuse is based on filter equality plus required column IDs, not literal query equality; data is remapped from SQLite-safe aliases back to human-readable IDs after fetch; sort changes can re-sort existing tree without requerying.
