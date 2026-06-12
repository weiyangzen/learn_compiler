# Research: sources/rust/compiler/rustc_mir_transform/src/coverage/counters/balanced_flow.rs

## Purpose
This module provides a non-destructive balanced-flow view over a control-flow graph. Balanced flow means every node's execution count can be related to the sum of its incoming and outgoing edge flows, which is useful for coverage counter allocation.

## Important APIs/data structures
`BalancedFlowGraph<G>` wraps an underlying directed graph, a `DenseBitSet` of nodes with synthetic sink edges, and a synthetic `sink` node. It implements `DirectedGraph`, `StartNode`, and `Successors` for the augmented graph.

## Control flow
`for_graph` first identifies nodes that need sink edges because they have no successors or because a caller-supplied predicate forces one. It starts a reverse DFS from those nodes. After completing the search, it adds sink edges from nodes not reverse-reachable from any sink-edge node, which captures inescapable loops. The synthetic sink is assigned the index immediately after the real graph nodes. Successor iteration returns real successors plus an optional sink edge for real nodes, and a synthetic edge from the sink back to the start node.

## Dependencies
It depends on graph traits and traversal utilities from `rustc_data_structures`, `ReversedGraph`, `DepthFirstSearch`, `DenseBitSet`, and `Idx` node indexing.

## Integration points
`coverage/counters.rs` uses this wrapper before running node-flow analysis. The caller can force sink edges for nodes such as coverage graph nodes that are not out-summable, while the wrapper handles terminal nodes and inescapable loops uniformly.

## Risks
The wrapper assumes all underlying nodes are reachable from the start. Synthetic sink indexing assumes node indices are dense and that `Node::new(graph.num_nodes())` is valid. If the force-sink predicate is wrong, later counter allocation can derive invalid flow equations.

## Test/build signals
Tests should cover ordinary exits, multiple returns, forced sink-edge nodes, inescapable loops, and sink-to-start behavior. Node-flow tests indirectly validate that every node in the balanced graph has at least one successor.
