# Research: sources/perfetto/ui/src/components/widgets/sql/table/simple_column.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/simple_column.ts`
- Purpose: minimal `TableColumn` implementation that renders a single SQL column with default formatting/context-menu behavior.
- Important symbols: `SimpleColumn.column`, `type = undefined`, `primaryColumn()`, and `renderCell()` delegating to `renderStandardCell`.
- Dependencies/integration: depends on `SqlValue`, `SqlColumn`, `TableManager`, and `render_cell_utils`.
- Risks/study notes: does not surface SQL type information, so downstream features that depend on `type` must wrap it elsewhere; `primaryColumn()` is local API only, not part of `TableColumn` interface shown here.
