# Research: sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/multi_node_operations_unittest.ts

Source group: `group-007590-18066662f054`
Grouped report: `Docs/researches/groups/group-007590-18066662f054_research.md`

## `sources/perfetto/ui/src/plugins/dev.perfetto.DataExplorer/multi_node_operations_unittest.ts`
- Purpose: unit tests for multi-selection workflows such as copy, paste, batched delete/undo, and selection maintenance.
- Important symbols/configuration: `HistoryManager` is the main state-history dependency; `beforeEach` creates a mock `test_table` in `SqlModules` and registers core nodes.
- Dependencies exercised: `TableSourceNode`, `FilterNode`, `addConnection`, and `getAllNodes`.
- Integration role: validates invariants the UI handlers need for bulk operations, especially that relative layout positions survive copy/paste and that one bulk delete maps to one undo step.
- Key behaviors under test: relative position capture using min-X/min-Y anchoring; docked-node handling when a node lacks explicit layout; cloning semantics producing fresh `nodeId`s on repeated paste; restoration of pasted connections; undo restoring an entire connected subgraph; fallback primary selection when the current one is removed.
- Risks: several tests explicitly “simulate” handler logic instead of calling production handlers, so they are good invariant tests but not full end-to-end coverage. If actual UI code changes independently, these tests may still pass.
