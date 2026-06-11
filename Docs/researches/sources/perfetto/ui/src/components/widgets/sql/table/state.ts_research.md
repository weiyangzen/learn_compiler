# Research: sources/perfetto/ui/src/components/widgets/sql/table/state.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/state.ts`
- Purpose: state machine for SQL table data loading, visible columns, sorting, filters, pagination, and SQL request construction.
- Important symbols: `ROW_LIMIT = 100`; `SqlTableState` tracks `columns`, `orderBy`, `offset`, `request`, `data`, and cached `rowCount`; `buildSqlSelectStatement` maps `TableColumn`s to aliases using `tableColumnAlias`; `reload()` handles async request churn and redraw scheduling.
- Dependencies/integration: central consumer of `buildSqlQuery`, `Filters`, `tableColumnId`, `sqlColumnId`, `Trace.engine.query`, and `raf`; emits SQL with optional module imports via `INCLUDE PERFETTO MODULE ...`.
- Risks/study notes: `reload()` guards only by `this.request !== request`, so stale row-count work can still happen; `getSelectableColumns` is buggy as written because `columns.concat(...)` result is ignored; `hideColumnAtIndex`/replacement clear sorts on removed columns but do not prune filters; count queries rerun only when filters change, not when `prefix` or imports would affect semantics.
