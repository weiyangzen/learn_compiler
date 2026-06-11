# Research: sources/perfetto/ui/src/components/widgets/sql/table/table_column.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/table_column.ts`
- Purpose: defines the core `TableColumn` UI abstraction plus helper identities/aliases and render-context contracts.
- Important symbols: `TableManager`, `RenderCellContext`, `ListColumnsContext`, `TableColumn` interface, `tableColumnId`, `tableColumnAlias`, `columnTitle`, and `RenderedCell`.
- Dependencies/integration: sits between SQL-level `SqlColumn`/types and UI-level rendering, menus, derived-column expansion, and table interactions.
- Risks/study notes: `tableColumnAlias` escapes non-identifier characters by char code and doubles `_`, so alias stability depends on this exact scheme; comments note `getTitle` should ideally return `m.Children`, hinting current API limits UI richness.
