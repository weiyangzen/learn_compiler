# Research: sources/perfetto/ui/src/components/widgets/datagrid/column_info_menu.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/column_info_menu.ts`
Purpose: Read-only submenu exposing resolved metadata for a grid column. Important symbols: `ColumnInfoMenu`; it shows column id, field path, optional aggregate function, schema type, parameterized-key info, and presence of custom renderer/formatter. Dependencies/integration: consumes `ColumnInfo` from `datagrid_schema.ts` and shared `MenuItem`. Risks/study notes: informational only, but useful when debugging schema resolution and aggregate/pivot column identity.
