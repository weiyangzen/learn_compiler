# Research: sources/llvm-project/llvm/lib/Target/X86/ImmutableGraph.h

Source group: `group-006611-57bdedbb4b24`
Grouped report: `Docs/researches/groups/group-006611-57bdedbb4b24_research.md`

## `sources/llvm-project/llvm/lib/Target/X86/ImmutableGraph.h`
- Purpose: header-only immutable DAG container optimized for dense traversal and compact node/edge set representations.
- Important symbols: template `ImmutableGraph<NodeValueT, EdgeValueT>`, nested `Node`, `Edge`, `NodeSet`, `EdgeSet`, plus `ImmutableGraphBuilder<GraphT>` and `GraphTraits` specialization.
- Data model: graph storage is two contiguous arrays (`Node[]`, `Edge[]`); each node stores a pointer to the start of its edge run, and a terminator node stores the final end pointer. `NodeSet`/`EdgeSet` use `BitVector` keyed by array indices for O(1)-style membership and compact memory.
- Integration role: provides LLVM graph traversal compatibility through `GraphTraits`, making it usable with generic graph algorithms while preserving cache locality.
- Risks/study notes: `size_type` is `int`, so very large graphs are constrained; iterator end is encoded with `-1`; correctness assumes nodes/edges belong to the owning graph; `trim()` remaps indices but trusts caller-supplied trim sets to preserve intended DAG semantics.
