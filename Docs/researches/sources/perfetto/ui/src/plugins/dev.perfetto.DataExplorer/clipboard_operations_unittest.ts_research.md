# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/clipboard_operations_unittest.ts

Source group: `group-007588-28bca60b7048`
Grouped report: `Docs/researches/groups/group-007588-28bca60b7048_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/clipboard_operations_unittest.ts`
- Purpose: unit tests for clipboard copy/paste behavior in the Data Explorer query builder.
- Important symbols: covers empty selection/clipboard cases, relative position calculation, docked-node handling, cloning semantics, primary/secondary connection capture, layout offsetting, multiple pastes, connection restoration, and preservation of existing layouts.
- Dependencies/integration: uses Jest-style `describe/it/expect`, `createMockNode`, `connectNodes`, real `TableSourceNode` for clone-ID behavior, and mocked `Trace`/`SqlModules`.
- Risks: tests validate structural behavior but not integration with the full graph UI/store; ordering expectations assume `getAllNodes` and root-node iteration remain stable.
- Study notes: the test suite documents the intended semantics better than the implementation comments in a few places, especially around docked nodes and repeat pastes.
