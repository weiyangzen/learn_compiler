# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/dashboard_node.ts

Source group: `group-007594-ed34d123c962`
Grouped report: `Docs/researches/groups/group-007594-ed34d123c962_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/dashboard_node.ts`
- Purpose: terminal/export node that republishes an upstream query result as a dashboard data source rather than transforming the SQL itself.
- Important symbols: `DashboardNodeAttrs.exportName`, `isDashboardNode()` type guard, runtime-only `graphId`, `publishExportedSource()`, and `resolveTableName()` which asynchronously backfills `tableName` after execution.
- Dependencies: uses `dashboardRegistry` and `DashboardDataSource`, Mithril widgets for modify/details/results panels, and `NodeIssues` for validation errors; `getStructuredQuery()` is a pure pass-through to `primaryInput`.
- Integration role: bridges query-builder graphs into a global dashboard registry, exposing name, columns, graph ownership, and a `requestExecution` callback that delegates execution/table lookup through `NodeContext`.
- Risks: exported-source lifecycle is tied to `onPrevNodesUpdated()` and export-name changes, so missed calls leave registry state stale; `graphId` is runtime-only and defaults to `''`; `requestExecution` mutates the same `source` object asynchronously, which assumes registry consumers tolerate in-place updates.
- Study notes: this node is mostly side-effectful metadata plumbing; unlike most nodes, its business value is in registry publication, not structured-query mutation.
