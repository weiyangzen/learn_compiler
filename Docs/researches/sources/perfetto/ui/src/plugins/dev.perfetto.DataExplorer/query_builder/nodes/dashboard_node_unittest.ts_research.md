# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/dashboard_node_unittest.ts

Source group: `group-007594-ed34d123c962`
Grouped report: `Docs/researches/groups/group-007594-ed34d123c962_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/dashboard_node_unittest.ts`
- Purpose: validates `DashboardNode` basics plus registry publication/removal/update behavior and execution callback wiring.
- Important assertions: validation requires a valid primary input; published sources inherit columns and default names from the input; multiple `onPrevNodesUpdated()` calls overwrite instead of duplicating; `requestExecution` must call `requestNodeExecution(parentNodeId)` and optionally resolve `tableName`.
- Dependencies: relies on `dashboardRegistry` global state, mock source nodes, and connect helpers.
- Integration role: this test file is the clearest specification for how dashboard export state should evolve as upstream columns, names, or connections change.
- Risks/gaps: tests do not cover stale registry entries when nodes are destroyed without `onPrevNodesUpdated()`, nor concurrent `requestExecution` races; `graphId` behavior is effectively untested.
- Study notes: the suite confirms that export naming fallback order is `trimmed exportName -> input title -> "Unnamed export"`.
