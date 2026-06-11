# Research: sources/perfetto/ui/src/components/widgets/datagrid/column_filter_menu.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/column_filter_menu.ts`
Purpose: Full column-header filter menu system, including distinct-value pickers, freeform text/number inputs, glob helpers, null filters, and type-based option selection. Important symbols: `toCaseInsensitiveGlob`, `DistinctValuesSubmenu`, `TextFilterSubmenu`, `FilterMenu`, and the renderer functions that dispatch by `ColumnType`. Dependencies/integration: uses `DataSource.useDistinctValues`, `FuzzyFinder`, form/input widgets, `FilterOpAndValue`, and the `structuredQueryCompatMode` flag to suppress unsupported negated glob operations. Risks/study notes: distinct-value submenus keep local selection state until Apply; text glob building only case-folds alphabetic characters; option availability depends on schema-declared `columnType`, so mistyped metadata can expose wrong filtering affordances.
