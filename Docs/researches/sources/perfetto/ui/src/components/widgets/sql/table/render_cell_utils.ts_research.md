# Research: sources/perfetto/ui/src/components/widgets/sql/table/render_cell_utils.ts

Source group: `group-007580-e07337bce4d5`
Grouped report: `Docs/researches/groups/group-007580-e07337bce4d5_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/render_cell_utils.ts`
- Purpose: shared rendering and context-menu/filter helpers for simple SQL table cells.
- Important symbols: `LegacySqlTableFilterOptions` maps human labels to SQL operators; `getStandardFilters` emits filter menu items based on runtime value type; `getStandardContextMenuItems` adds copy and filter submenus; `renderStandardCell` returns `RenderedCell` with alignment/null metadata and optional menu.
- Dependencies/integration: uses `MenuItem`, clipboard helper, `sqliteString`, `sqlValueToReadableString`, and `TableManager.filters.addFilter`.
- Risks/study notes: string filter options are intentionally minimal (`=`/`!=`) despite `glob` being defined; numeric filters interpolate raw values directly; null handling routes through `IS NULL`/`IS NOT NULL`; this is labeled “Legacy” and likely coexists with newer filter abstractions.
