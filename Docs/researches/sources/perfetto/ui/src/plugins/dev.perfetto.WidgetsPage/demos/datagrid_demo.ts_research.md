# Research: sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/datagrid_demo.ts

Source group: `group-007603-7b8419b93d1a`
Grouped report: `Docs/researches/groups/group-007603-7b8419b93d1a_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.WidgetsPage/demos/datagrid_demo.ts`
- Purpose: substantial `DataGrid` demo covering in-memory schema-driven data, SQL-backed schema-driven data, nested references, parameterized columns, export/error surfaces, and custom cell rendering.
- Important symbols/config: `ErrorEmulatingDataSource`, cached `SQLDataSource`, `SLICE_SQL_SCHEMA`, `SLICE_UI_SCHEMA`, `EMPLOYEE_SCHEMA`, `EMPLOYEE_DATA`, and `renderDataGrid(app)`. Notable schema features: `ref`, self-reference, `parameterized` columns, SQL `expression`, `parameterKeysQuery`, and a custom `cellRenderer` for `all_args`.
- Dependencies/integration: relies on `DataGrid`, `InMemoryDataSource`, `SQLDataSource`, schema registry types, `App`, query-result types, and the showcase/doc helpers.
- Integration role: this is both a widget demo and a reference for how UI schema and SQL schema cooperate: `SQLDataSource` uses the SQL schema to build queries/JOINs, while `DataGrid` uses UI schema for titles/types/renderers.
- Risks: module-level caches persist across page lifetime; SQL data source is created once and never refreshed if the trace changes. The error-emulation wrapper only forces row/export failures; distinct values and parameter keys still delegate through.
- Study notes: the flattened `EMPLOYEE_DATA` rows demonstrate how nested schema references map to dot-path fields. The `all_args` renderer is a concrete example of converting raw JSON-ish SQL output into a friendlier cell UI.
