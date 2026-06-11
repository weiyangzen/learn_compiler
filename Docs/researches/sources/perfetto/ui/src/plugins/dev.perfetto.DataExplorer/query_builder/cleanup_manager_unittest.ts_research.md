# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/cleanup_manager_unittest.ts

Source group: `group-007591-9b529bd77b07`
Grouped report: `Docs/researches/groups/group-007591-9b529bd77b07_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/cleanup_manager_unittest.ts`
- Purpose: unit tests for `CleanupManager` disposal/error-handling behavior.
- Important symbols/configuration: mocked `QueryExecutionService`, lightweight `Trace`/`SqlModules`, and `createTestNode()` built from `TableSourceNode` with a forced `nodeId`.
- Dependencies/integration: tests only visible cleanup-manager contract, not deeper node behavior.
- Locked behaviors: dispose exceptions are swallowed, cleanup of empty/multiple node arrays is safe, `dropAllMaterializations()` runs during `cleanupAll`, and disposable nodes get `dispose()` called exactly once.
- Risks: mocked service only covers a subset of the real interface; tests do not assert `removeNode()` calls even though production code does that.
- Study notes: uses `Object.defineProperty` to override readonly `nodeId`, which signals test dependence on node identity rather than construction path.
