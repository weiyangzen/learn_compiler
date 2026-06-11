# Research: sources/perfetto/ui/src/components/widgets/sql/table/menus/add_column_filter_menu.ts

Source group: `group-007579-c80da4df9323`
Grouped report: `Docs/researches/groups/group-007579-c80da4df9323_research.md`

## `sources/perfetto/ui/src/components/widgets/sql/table/menus/add_column_filter_menu.ts`
- Purpose: menu UI for adding typed column filters interactively from a table column.
- Key symbols: `FILTERS`, `ParametrizedColumnFilter`, `parseValueByType()`, `autoDetectValue()`, `renderColumnFilterOptions()`.
- Integration: plugs into table column menus, writing new filter objects into `SqlTableState.filters`.
- Risks / study notes: user input is converted to SQL text immediately via `sqlValueToSqliteString`; boolean filtering normalizes to `1`/`0`; unsupported type parsing falls back to string/number autodetection, which may surprise for ambiguous numeric-looking text.
