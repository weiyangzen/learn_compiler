# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/union_node_unittest.ts

Source group: `group-007596-6108eb6c26ce`
Grouped report: `Docs/researches/groups/group-007596-6108eb6c26ce_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/union_node_unittest.ts`
- Purpose: verifies schema intersection, validation, cloning, and union query generation behavior.
- Important symbols: direct tests of private `getCommonColumns()`, preservation of checked flags through `onPrevNodesUpdated()`, and structural assertions on `experimentalUnion`.
- Dependencies: `UnionNode`, `QueryNode`, and structured-query test helpers.
- Integration role: defines user-visible semantics for disconnected secondary inputs, minimum arity, and checked-column projection.
- Risks highlighted: tests confirm name-only schema intersection but do not cover type mismatches, alias interactions, or runtime execution of the unioned query.
- Study notes: clone tests explicitly note that graph topology is not copied, only node-local `selectedColumns` state.
