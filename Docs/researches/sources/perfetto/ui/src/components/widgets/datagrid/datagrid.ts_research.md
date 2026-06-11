# Research: sources/perfetto/ui/src/components/widgets/datagrid/datagrid.ts

Source group: `group-007578-21e579e31e3b`
Grouped report: `Docs/researches/groups/group-007578-21e579e31e3b_research.md`

## `sources/perfetto/ui/src/components/widgets/datagrid/datagrid.ts`
Purpose: Main DataGrid controller/view that manages columns, filters, pivot/tree state, pagination, export, toolbar, menus, and row/column rendering against a pluggable `DataSource`. Important symbols: `DataGridAttrs`, `DataGridApi`, `DataGrid`, `buildDataSourceModel`, flat/pivot row/column builders, tree and pivot mutation methods, `renderCell`, `formatFilter`; controlled and uncontrolled modes coexist by mirroring props into internal state. Dependencies/integration: central hub for nearly every datagrid helper plus shared grid/button/menu/progress widgets; wraps raw row arrays in `InMemoryDataSource` when necessary. Risks/study notes: state surface is large and interactions are subtle, with notable hotspots around controlled/uncontrolled synchronization, alias-vs-field sorting, pivot/tree expansion modes, and internal hidden assumptions such as aggregate aliases equaling stable column ids; there appears to be a likely bug in flat-column header menus where `updateSort` is called with `field` instead of `colId`, while `updateSort` matches on `c.id`.
