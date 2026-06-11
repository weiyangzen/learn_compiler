# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_node_unittest.ts

Source group: `group-007598-3ce0cd282691`
Grouped report: `Docs/researches/groups/group-007598-3ce0cd282691_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_node_unittest.ts`
- Purpose: unit coverage for lightweight query-node helpers plus adjacent graph/query utilities.
- Important coverage:
  uniqueness and numeric-string shape of `nextNodeId`;
  truth table checks for `singleNodeOperation`;
  `queryToRun` and `isAQuery` behavior;
  `notifyNextNodes` propagation to `onPrevNodesUpdated`.
- Dependencies: Vitest/Jest-style assertions plus external helpers from `query_builder_utils` and `graph_utils`.
- Integration role: documents intended semantics around operation-change flags and downstream notifications more than deep node behavior.
- Risks/gaps:
  `ensureCounterAbove()` is untested here.
  The “setOperationChanged” block only mutates `context.hasOperationChanged` directly; it does not exercise any helper/API.
  Tests use heavily cast mock `QueryNode`s, so interface drift may not fail loudly.
- Study notes: comments clarify that downstream invalidation is expected elsewhere (`QueryExecutionService.invalidateNode`), not via `nextNodes` traversal here.
