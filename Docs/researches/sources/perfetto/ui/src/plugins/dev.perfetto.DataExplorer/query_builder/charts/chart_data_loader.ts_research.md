# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_data_loader.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/charts/chart_data_loader.ts`
- Purpose: small helper to fetch raw table rows for chart/datagrid use.
- Important symbols/configuration: `DataGridRow`, `DataGridResult`, `loadDatagridData(engine, tableName, limit = 100)`.
- Dependencies/integration: uses `Engine.query`, `QueryResult.columns()`, and iterator access via `result.iter({})`.
- Behavior: issues `SELECT * FROM ${tableName} LIMIT ${limit}`, materializes rows into plain objects, and reports `totalCount` as loaded row count.
- Risks: `totalCount` is not actual table cardinality, only fetched row count. SQL interpolation is safe only because caller guarantees trusted materialized table names.
- Study notes: this is intentionally minimal and does not handle pagination, filtering, or large result sets.
