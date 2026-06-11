# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/query_execution_service_unittest.ts

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/query_execution_service_unittest.ts`
- Purpose: validates queue semantics, error propagation, cancellation, stale-slot behavior, and manual-node skip-path logic for `QueryExecutionService`.
- Important symbols/configuration: mocked `Engine`, `createTestNode()` using `TableSourceNode`, `mockSuccessfulExecution`, `mockInitialLoad`, `mockFreshNode`.
- Dependencies: `QueryExecutionService`, `QueryNode`, `TableSourceNode`, `Trace`, `SqlModules`, `Engine`, `Mocked` from Vitest.
- Integration role: codifies the concurrency contract of the execution queue and the subtle state machine around `initializedNodes` and `justExecutedNodes`.
- Risks/gaps: limited coverage of engine failure modes during summarizer creation/spec update, no tests for `getTableName()`, `removeNode()`, `dropAllMaterializations()`, or all-node sync behavior across larger graphs.
- Study notes: tests explicitly document the intended “one column discovery slot per execution” rule and FIFO/non-concurrent execution guarantees.
