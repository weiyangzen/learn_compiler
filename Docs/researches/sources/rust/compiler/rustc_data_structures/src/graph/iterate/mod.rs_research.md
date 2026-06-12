# Research: sources/rust/compiler/rustc_data_structures/src/graph/iterate/mod.rs

## Purpose

`graph/iterate/mod.rs` contains generic graph traversal utilities: postorder, reverse postorder, simple DFS iteration, and tri-color DFS with visitor callbacks and cycle detection.

## Important APIs/Data Structures

- `post_order_from`, `post_order_from_to`, and `reverse_post_order` return traversal vectors.
- `DepthFirstSearch<G>` is an iterator with start-node pushing and visited-set access.
- `NodeStatus` distinguishes `Visited` and `Settled` tri-color states.
- `TriColorDepthFirstSearch` runs iterative CLR-style DFS using explicit `Event`s.
- `TriColorVisitor` provides `node_examined`, `node_settled`, and `ignore_edge` hooks.
- `CycleDetector` breaks on back edges.

## Control Flow

Postorder traversal uses an explicit stack of node/successor iterator frames and marks an optional end node as already visited. `DepthFirstSearch` pushes start nodes, yields nodes in LIFO order, and inserts successors when first seen. Tri-color DFS pushes `Visited` and `Settled` events; first examination marks a node visited, schedules its settlement, then schedules successors unless the visitor ignores the edge. Re-examining a visited-but-unsettled node is how `CycleDetector` finds cycles.

## Dependencies

The module depends on graph traits, `DenseBitSet`, `IndexVec`, `IndexSlice`, and `std::ops::ControlFlow`.

## Integration Points

It backs convenience functions in `graph/mod.rs`, cycle detection, and compiler analyses that need predictable nonrecursive traversals.

## Risks

Traversal order follows successor iterator order and stack LIFO behavior; callers should not assume a canonical order unless their graph implementation is stable. Tri-color visitor callbacks do not include the source node for examined edges, which limits some analyses.

## Test/Build Signals

Signals are the included iterate tests for diamond postorder, cycle detection, DFS contents, and debug formatting, plus downstream graph analysis tests.
