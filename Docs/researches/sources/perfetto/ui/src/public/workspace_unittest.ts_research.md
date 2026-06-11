# Research: sources/perfetto/ui/src/public/workspace_unittest.ts

Source group: `group-007605-696b8c4abfbb`
Grouped report: `Docs/researches/groups/group-007605-696b8c4abfbb_research.md`

## `sources/perfetto/ui/src/public/workspace_unittest.ts`
- Purpose: unit tests for workspace/track-tree indexing, ordering, visibility ancestry, flattening, and cloning.
- Important coverage: index propagation when adding/removing nested groups before/after workspace attachment; `findClosestVisibleAncestor`; `addChildInOrder`; `flatTracksOrdered`; shallow vs deep `clone`.
- Integration role: regression net for the mutable workspace tree implementation.
- Risk/study note: test names include a duplicate `getNodeByKey`; coverage is good for indexing/order behavior but does not exercise pinned-track behavior.
