# Research: sources/perfetto/ui/src/components/widgets/datagrid/cell_filter_menu.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/cell_filter_menu.ts`
Purpose: Context-menu helper that derives quick filters from a single cell value. Important symbols: `CellFilterMenu`; it offers equality filters for non-null values, glob presets from current text selection for string cells, numeric comparisons for numeric cells, and null checks for null cells. Dependencies/integration: uses `SqlValue`, `isNumeric`, `MenuItem`, and emits `FilterOpAndValue` consumed by `datagrid.ts`. Risks/study notes: string glob suggestions depend on `window.getSelection()`, so behavior is browser-stateful and not purely cell-based; undefined is not modeled separately because SQL values are expected to be null-or-value.
