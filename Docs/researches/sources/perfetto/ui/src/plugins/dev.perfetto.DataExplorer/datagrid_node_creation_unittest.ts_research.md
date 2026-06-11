# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/datagrid_node_creation_unittest.ts

Source group: `group-007589-2b830e17d687`
Grouped report: `Docs/researches/groups/group-007589-2b830e17d687_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/datagrid_node_creation_unittest.ts`
- Purpose: unit tests for joinid parsing, reuse detection for `AddColumnsNode`, and filter-node insertion/update behavior from datagrid actions.
- Important symbols: coverage centers on `parseJoinidColumnField`, `findMatchingAddColumnsNode`, and `addFilter`; helper `createJoinidColumn`; mocked `DatagridNodeCreationDeps`.
- Dependencies: test scaffolding from `query_builder/testing/test_utils` (`createMockNode`, `createColumnInfo`, `connectNodes`), concrete node classes `FilterNode` and `AddColumnsNode`, plus lightweight fake `Trace`/`SqlModules`.
- Integration role: codifies the intended graph-edit semantics without invoking the full UI. In particular it verifies when the code reuses an existing filter child versus inserting a new filter between nodes.
- Risks/gaps: there is no direct test coverage for `addColumnFromJoinid`, which is the more failure-prone branch because it touches node registry, SQL table lookup, and secondary-input wiring. State assertions mostly count updates/nodes and do not inspect full graph/root-node consistency.
- Study notes: these tests reinforce that “single state update per logical operation” is a design goal, aligning with history-manager expectations elsewhere in the feature.
