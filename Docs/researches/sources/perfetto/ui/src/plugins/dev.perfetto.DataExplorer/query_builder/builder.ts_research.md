# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/builder.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/builder.ts`
- Purpose: main Mithril container for the query builder UI; coordinates graph display, selected-node explorer, results drawer, manual execution, query/result state, and keyboard-triggered execution.
- Important symbols/configuration: `BuilderAttrs`, `SelectedView`, sidebar width bounds (`250/500/800`), `SIDE_PANEL_WIDTH = 60`, `drawerVisibility`, `query`, `response`, `dataSource`, `selectedNode`, and `onNodeQueryAnalyzed` stale-callback guard.
- Dependencies/integration: composes `Graph`, `NodePanel`, `ResultsPanel`, `DrawerPanel`, `ResizeHandle`, `NavigationSidePanel`, `SQLDataSource`, and `QueryExecutionService`; uses graph utilities for downstream invalidation and full-node enumeration.
- Execution model: manual runs call `queryExecutionService.processNode(..., {manual: true})`; automatic analysis/execution is surfaced through `NodePanel` callbacks. Successful execution materializes a table-backed `SQLDataSource`.
- Risks: state is split across builder, node panel, and query execution service; race prevention depends on `callbackNode === this.previousSelectedNode`. Collapsed explorer behavior and sidebar width restoration are UI-stateful and easy to regress.
- Study notes: `handleExecutionSuccess` is the main bridge from materialized query results to datagrid rendering; `setNodeIssuesFromResponse` is where validation, warnings, and “no rows” become persistent UI issues.
