# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_propagation_unittest.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/node_propagation_unittest.ts`
- Purpose: regression-heavy tests for downstream schema propagation when upstream nodes rename, remove, reorder, or aggregate columns.
- Important coverage: modify-columns to aggregation propagation; long-chain propagation; mixed node-type chains; preservation/loss of checked state on rename; valid vs invalid aggregation outputs; multiple sequential edits.
- Dependencies: concrete `ModifyColumnsNode`, `AggregationNode`, test helpers.
- Integration role: documents and protects a key reactive contract: downstream nodes must refresh derived columns via `onPrevNodesUpdated`.
- Risks: these are behavior tests rather than unit-isolated tests; they assume current semantics for checked-state loss and placeholder/manual naming precedence.
- Study notes: comments explicitly call out prior regressions and expected propagation model, making this file a strong behavioral spec for schema update logic.
