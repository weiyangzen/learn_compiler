# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph_utils.ts

Source group: `group-007592-07036deb9975`
Grouped report: `Docs/researches/groups/group-007592-07036deb9975_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/query_builder/graph_utils.ts`
- Purpose: central graph traversal, mutation, docking/layout, cycle detection, grouping, and connection consistency helpers.
- Important symbols: traversal (`getAllNodes`, `getAllDownstreamNodes`, `getAllUpstreamNodes`, `findNodeById`), graph mutation (`insertNodeBetween`, `reconnectParentsToChildren`, `captureAllChildConnections`), docking/layout (`findDockedChildren`, `getEffectiveLayout`, `calculateUndockLayouts`, `applyUndockLayouts`), connection ops (`addConnection`, `removeConnection`, `validateSecondaryInputs`, `wouldCreateCycle`), grouping (`createGroupFromSelection`, `applyGroupRewiring`, `ungroupNode`).
- Dependencies: `QueryNode` structure, `singleNodeOperation`, `SecondaryInputSpec`, `GroupNode`, `Result` helpers.
- Integration role: this is the model-layer utility module used by graph rendering, builder mutations, grouping, and tests.
- Risks: many functions mutate graph objects and arrays in place; callers must understand bidirectional invariants. `addConnection` does not enforce max secondary-input cardinality itself; validation is separate. Grouping assumes exactly one output node and explicitly disallows nested groups. Traversal optionally descends into `GroupNode.innerNodes`, which changes discoverability semantics depending on `traverseGroups`.
- Study notes: connection semantics distinguish “single-input operation” nodes from pure multi-source nodes; for the former, unspecified port means primary input, while for multi-source nodes unspecified port means first free secondary slot.
