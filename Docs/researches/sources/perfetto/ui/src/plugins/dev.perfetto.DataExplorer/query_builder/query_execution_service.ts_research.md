# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/query_execution_service.ts

Source group: `group-007597-7acd75cba211`
Grouped report: `Docs/researches/groups/group-007597-7acd75cba211_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/query_execution_service.ts`
- Purpose: serializes Data Explorer query execution, manages TP summarizer lifecycle/sync, tracks node staleness, and supports manual-execution UX.
- Important symbols: `QueryExecutionService`; `executeWithCoordination`; `processNode`; `syncWithTP`; `buildAllStructuredQueries`; `isNodeStale`; `handleManualNodeQueryChange`; `resetNode`; `removeNode`; `dropAllMaterializations`.
- Dependencies: `uuidv4Sql`, protobuf `TraceSummarySpec`, `Engine`, `Query`, `QueryNode`.
- Integration role: this is the execution coordinator between query-builder nodes and the trace processor summarizer API, including lazy materialization lookup, “Run Query” semantics, queueing, and stale/fresh state propagation back to UI.
- Risks: service state is global to the graph (`allNodes`, `summarizerId`, stale maps) and assumes a single serialized execution stream; `clearPendingExecution()` cancels queued work but not the currently running operation; `dropAllMaterializations()` does not clear local staleness/initialization caches; error handling assumes engine responses follow the documented `error/exists/tableName/sql` contract.
- Study notes: `autoExecute=false` has a distinct skip path after first sync; `justExecutedNodes` grants exactly one post-execution “column discovery” change that does not mark a node stale; TP is treated as the source of truth for materialization existence.
