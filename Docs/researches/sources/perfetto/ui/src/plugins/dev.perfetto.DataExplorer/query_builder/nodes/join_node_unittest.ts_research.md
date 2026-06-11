# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/join_node_unittest.ts

Source group: `group-007595-7987addd0a90`
Grouped report: `Docs/researches/groups/group-007595-7987addd0a90_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/join_node_unittest.ts`
- Purpose: tests join-node defaults, column-selection behavior, validation rules, structured-query generation, and serialization round-trip of checked/aliased columns.
- Important symbols/config: local `createJoinNodeWithInputs(...)` helper, `createCheckedColumns(...)`, mock nodes with custom `getStructuredQuery()`, and assertions over `experimentalJoin` plus `selectColumns`.
- Dependencies: `JoinNode`, `QueryNode`, `ColumnInfo`, `protos`, test utilities.
- Integration role: captures the important persisted-state contract that column checked flags and aliases survive deserialization and reconnection. Also documents that constructor-populated columns start unchecked when no saved state exists.
- Risks/study notes: tests use simplified `ColumnInfo` objects without type/description fields, so only join-specific state is under test. Equality/freeform query assertions focus on proto shape rather than full SQL semantics.
