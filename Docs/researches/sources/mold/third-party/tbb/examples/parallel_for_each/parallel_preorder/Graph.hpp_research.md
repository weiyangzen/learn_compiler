# Research: sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/Graph.hpp

Source group: `group-007398-4d98db4a1821`
Grouped report: `Docs/researches/groups/group-007398-4d98db4a1821_research.md`

## `sources/mold/third-party/tbb/examples/parallel_for_each/parallel_preorder/Graph.hpp`
- Purpose: Defines the graph model for the preorder example.
- Key symbols: `OpKind`, `ArityOfOp`, `Cell`, `Graph`.
- Dependencies/integration: `Cell::value_type` is `Matrix`; `ref_count` is the synchronization primitive consumed by the traversal body.
- Risks/study notes: `Cell`’s default constructor leaves fields uninitialized; callers must establish graph structure before traversal.
