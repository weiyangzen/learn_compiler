# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/cleanup_manager.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/cleanup_manager.ts`
- Purpose: central cleanup coordinator for Data Explorer node resources and materialized-query state.
- Important symbols/configuration: `CleanupManager`, `isDisposable`, `cleanupNode`, `cleanupNodes`, `cleanupAll`.
- Dependencies/integration: works with `QueryNode` and `QueryExecutionService`; assumes some nodes may implement a `dispose()` pattern.
- Behavior: per-node cleanup calls `dispose()` if present, catches dispose errors, and always calls `queryExecutionService.removeNode(nodeId)`. Full cleanup then calls `dropAllMaterializations()` after synchronous JS-side disposal.
- Risks: disposal detection is structural and shallow. Async cleanup ordering is documented but only JS disposal is guaranteed before table dropping.
- Study notes: table/materialization cleanup is delegated to the service, not the nodes.
