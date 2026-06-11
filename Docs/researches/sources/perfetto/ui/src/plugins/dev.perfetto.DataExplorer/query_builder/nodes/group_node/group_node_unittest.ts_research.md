# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/group_node/group_node_unittest.ts

Source group: `group-007595-7987addd0a90`
Grouped report: `Docs/researches/groups/group-007595-7987addd0a90_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/nodes/group_node/group_node_unittest.ts`
- Purpose: unit coverage for `GroupNode` construction, validation, cloning, passthrough query generation, and secondary input port naming.
- Important symbols/config: `ExternalGroupConnection`, `createGroupFromSelection`, `unwrapResult`, `expectValidationSuccess`, `STANDARD_TABLE_COLUMNS`.
- Dependencies: `GroupNode`, `NodeType`, graph/test utilities.
- Integration role: codifies group semantics as a graph wrapper with delegated output schema from `endNode`, required inner graph validity, and clone-time remapping of inner nodes plus external connections.
- Risks/study notes: tests exercise object remapping heavily, especially clone behavior. They verify source node preservation for external edges while requiring cloned inner targets, which is central to correct group serialization/rewiring.
