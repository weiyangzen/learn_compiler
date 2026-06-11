# Research: sources/llvm-project/llvm/tools/llvm-reduce/deltas/Delta.h

Source group: `group-007216-886d2ccb86a5`
Grouped report: `Docs/researches/groups/group-007216-886d2ccb86a5_research.md`

## `sources/llvm-project/llvm/tools/llvm-reduce/deltas/Delta.h`
Defines the generic reduction vocabulary: `Chunk`, `DenseMapInfo<Chunk>`, `Oracle`, `ReductionFunc`, and `runDeltaPass`. `Oracle::shouldKeep()` is the critical sequencing API; its index-based design means every specialized reducer must enumerate opportunities in a deterministic order during both counting and mutation. Integration role is foundational across all `deltas/*` files. Main study point is the invariant that “counting mode” and “mutation mode” must visit the exact same opportunities.
