# Research: sources/rust/compiler/rustc_data_structures/src/graph/vec_graph/tests.rs

## Purpose
This file validates the compact adjacency representation implemented by `vec_graph/mod.rs`, including the optional predecessor index and compatibility with generic graph traversal.

## Important APIs/Data Structures
The test helpers build `VecGraph<usize>` and `VecGraph<usize, true>` over the same seven-node graph. Assertions exercise `DirectedGraph::num_nodes`, inherent `successors`, inherent `predecessors` on the back-reference variant, and `crate::graph::depth_first_search`.

## Control Flow
Each test constructs a fresh graph from edge pairs. `successors` checks all nodes, including isolated node `6` and sink nodes. `predecessors` confirms only the back-reference graph exposes incoming edges. `dfs` collects traversal results from node `0`.

## Dependencies
The tests import `super::*` for `VecGraph` and `crate::graph` for traversal helpers.

## Integration Points
The DFS test is the key cross-module signal: it confirms `VecGraph`'s `Successors` implementation works with generic traversal machinery rather than only direct slice access.

## Risks
The test graph is small and does not cover out-of-range input edges, duplicate edges, self-loops, or empty graphs. It also relies on deterministic successor ordering produced by sorting edge pairs.

## Test/Build Signals
The expected DFS order is `0, 1, 3, 4, 2`, reflecting the traversal implementation's stack behavior over successor order.
