# Research: sources/perfetto/src/trace_processor/importers/memory_tracker/graph.cc

Source group: `group-007510-471c5882fad0`
Grouped report: `Docs/researches/groups/group-007510-471c5882fad0_research.md`

## `sources/perfetto/src/trace_processor/importers/memory_tracker/graph.cc`
- Purpose: implements the global/process memory graph data structure, node/edge creation, path-based node insertion, and depth-first traversals.
- Important symbols: `GlobalNodeGraph`, nested `Process`, `Node`, `Edge`, `CreateGraphForProcess`, `AddNodeOwnershipEdge`, `Process::CreateNode/FindNode`, preorder/postorder iterators.
- Dependencies: public memory-tracker graph API, `base::SplitString`, STL containers.
- Integration role: foundational ownership/tree graph used by memory graph processing code to model per-process and shared allocator nodes plus ownership edges.
- Risks: `nodes_by_id_` uses `emplace` without visible duplicate handling, so repeated non-empty ids may keep the first mapping silently. `PostOrderIterator` comments mention cycle detection, but implementation only tracks path membership implicitly and does not report cycles explicitly.
- Study notes: path strings are split on `/` to auto-create intermediate nodes; traversal order visits process roots in reverse map order and appends shared-memory root last.
