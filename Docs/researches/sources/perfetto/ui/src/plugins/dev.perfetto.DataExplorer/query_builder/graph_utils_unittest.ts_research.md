# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph_utils_unittest.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph_utils_unittest.ts`
- Purpose: comprehensive unit coverage for traversal, cycle detection, docking detection, group creation/rewiring/ungrouping, and group-aware traversal.
- Important coverage: empty/single/cyclic/diamond traversal cases; upstream vs downstream directionality; docked-child identification; grouping validation errors; rewiring effects on external and outer nodes; round-trip ungroup restoration.
- Dependencies: graph utilities, concrete/source test nodes, group node, mock-node helpers, result unwrapping.
- Integration role: codifies graph invariants that editor and serializer logic depend on.
- Risks: heavy reliance on mock behavior and in-memory object identity; does not appear to test `insertNodeBetween`, `applyUndockLayouts`, or secondary-input validation directly.
- Study notes: tests document design intent that inner group nodes are discoverable via `getAllNodes` unless `traverseGroups: false`.
