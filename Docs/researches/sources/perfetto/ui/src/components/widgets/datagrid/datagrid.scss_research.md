# Research: sources/perfetto/ui/src/components/widgets/datagrid/datagrid.scss

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/datagrid.scss`
Purpose: Styles for the grid shell, toolbar, aggregate cells, fuzzy search menus, chips, and drill-down affordances. Important configuration: flex column layout with optional fill-height, toolbar left/right regions, muted group-by highlighting, animated aggregate loading dots, and reusable distinct-values menu styling. Dependencies/integration: imported by `datagrid.ts`; class names align with toolbar/filter/menu helpers across the datagrid subcomponents. Risks/study notes: styling assumes the shared widget class structure (`pf-menu-item`, `pf-visible-on-row-hover`, etc.); naming mixes `pf-data-grid` and `pf-datagrid` prefixes.
