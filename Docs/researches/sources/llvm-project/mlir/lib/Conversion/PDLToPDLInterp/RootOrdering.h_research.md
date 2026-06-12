# Research: sources/llvm-project/mlir/lib/Conversion/PDLToPDLInterp/RootOrdering.h

## Purpose
Defines the graph and solver interface used to select an efficient traversal ordering for multi-root PDL patterns. The problem is modeled as a minimum-weight directed spanning arborescence.

## Important APIs/data structures
`RootOrderingEntry` stores a lexicographic cost pair and a connector `Value`. `RootOrderingGraph` is a target-indexed adjacency map whose inner map is keyed by source root. `OptimalBranching` exposes `solve`, `getRootOrderingParents`, and `preOrderTraversal`; `EdgeList` stores `(child, parent)` pairs.

## Control Flow
The header describes the expected lifecycle: construct a solver with a graph and root, call `solve` to populate parent choices, then call `preOrderTraversal` to get traversal edges for predicate construction.

## Dependencies
Uses MLIR `Value`, LLVM `DenseMap` and `SmallVector`, plus standard vectors/functions. The graph is intentionally independent of the PDL predicate classes.

## Integration Points
`PredicateTree.cpp` builds this graph from PDL operation roots and connector values, then uses the resulting branch tree to decide which roots to match downward and which to reach upward through users.

## Risks
Graph orientation is target-to-source in storage, which can be easy to misread. Costs combine additive depth and priority; callers must preserve that convention. The documented complexity is acceptable for small root counts but could become expensive for patterns with many roots.

## Test/build signals
Build checks consumers agree on graph aliases. Tests should verify source/target orientation, connector preservation in the original graph, parent maps after `solve`, and deterministic traversal order.
