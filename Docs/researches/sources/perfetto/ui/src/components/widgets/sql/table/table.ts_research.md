# Research: sources/perfetto/ui/src/components/widgets/sql/table/table.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/table.ts`
- Purpose: renders the interactive SQL table grid, column header menus, context menus, and loading/error overlays.
- Important symbols: `SqlTableConfig`; local `renderCell()` maps `sqlColumnId(column.display ?? column.column)` back through `state.getCurrentRequest().columns`; `AddColumnMenuItem` preserves insertion index across mod-click multi-add; `SqlTable.view()` builds `GridColumn` definitions with sort/hide/cast/transform/filter/add-column actions.
- Dependencies/integration: coordinates `SqlTableState`, `Grid`, `SelectColumnMenu`, `renderColumnFilterOptions`, `renderCastColumnMenu`, `renderTransformColumnMenu`, and optional external `addColumnMenuItems`.
- Risks/study notes: `className: 'sql-table'` does not match visible SCSS root `.pf-sql-table`; `getRenderCellContext.hasColumn` appears inverted, returning `true` when column is absent; row rendering depends on alias lookups staying consistent with `display` vs `column` choice in request building.
