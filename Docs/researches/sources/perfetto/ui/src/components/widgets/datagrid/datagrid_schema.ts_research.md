# Research: sources/perfetto/ui/src/components/widgets/datagrid/datagrid_schema.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/datagrid_schema.ts`
Purpose: Schema system for describing grid columns, nested references, parameterized fields, renderers, and export/filter metadata. Important symbols: `ColumnDef`, `SchemaRef`, `ParameterizedColumnDef`, `ColumnInfo`, type guards, `getDefaultVisibleColumns`, `getColumnInfo`; `getColumnInfo` resolves a dotted path in one traversal and returns header title parts plus rendering/filter info. Dependencies/integration: foundational for menus, export naming, filter affordances, and cell rendering across `datagrid.ts` and related helpers. Risks/study notes: parameterized fields collapse remaining path segments into one runtime key; `SchemaRef.filterType` is documented but not surfaced in `getColumnInfo`, so visible code does not propagate ref-level filter overrides; title/export behavior differs between rich `m.Children` and `titleString`.
