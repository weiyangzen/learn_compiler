# Research: sources/llvm-project/mlir/lib/Conversion/PDLToPDLInterp/RootOrdering.cpp

## Purpose
Implements Edmonds' optimal branching algorithm for choosing a minimum-cost directed spanning arborescence over PDL candidate roots. This controls how multi-root patterns are traversed.

## Important APIs/data structures
`OptimalBranching` owns a `RootOrderingGraph`, a selected root, and a `parents` map. Static helpers include `getCycle` for following parent links around a directed cycle and `contract` for cycle contraction. `preOrderTraversal` returns ordered `(child, parent)` edges.

## Control Flow
`solve` first picks the cheapest incoming edge for each non-root node. If the resulting parent relation is acyclic, it returns the accumulated cost. If a cycle is found, it contracts the cycle into a representative, recursively solves the smaller graph, redirects edges entering and leaving the cycle, restores parent links, and breaks the cycle at the selected incoming edge. `preOrderTraversal` inverts parents to children and performs a breadth-first traversal seeded by the root.

## Dependencies
Includes `RootOrdering.h`, LLVM dense maps/vectors, and standard utility support. It uses `Value` as graph node identity and `RootOrderingEntry::cost` for lexicographic cost comparisons.

## Integration Points
Called from `PredicateTree.cpp` once per candidate root unless the PDL rewrite specifies a root. Its edge order drives upward traversal generation.

## Risks
The algorithm asserts that the graph is strongly connected for the selected root set. Contracted edges intentionally drop connector values because connectors matter only in the original graph; misuse of contracted graph entries outside solving would be unsafe. Tie-breaking depends on stable `cost.second` IDs.

## Test/build signals
Unit-level signals should include acyclic graphs, single cycles, nested contractions, disconnected graph assertions, equal-cost tie behavior, and preorder stability relative to the input node order.
