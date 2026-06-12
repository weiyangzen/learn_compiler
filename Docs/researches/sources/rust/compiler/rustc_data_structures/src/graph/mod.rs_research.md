# Research: sources/rust/compiler/rustc_data_structures/src/graph/mod.rs

## Purpose

`graph/mod.rs` defines the shared graph trait vocabulary and top-level traversal convenience functions for rustc data structures.

## Important APIs/Data Structures

- Public modules: `dominators`, `iterate`, `linked_graph`, `reversed`, `scc`, and `vec_graph`; `reference` is private.
- Traits: `DirectedGraph`, `NumEdges`, `StartNode`, `Successors`, `Predecessors`, and alias trait `ControlFlowGraph`.
- `DirectedGraph::iter_nodes` assumes dense node indices `0..num_nodes`.
- Functions: `is_cyclic`, `depth_first_search`, and `depth_first_search_as_undirected`.

## Control Flow

Graph algorithms rely on `num_nodes` and dense `Idx` node values to allocate indexed vectors/bitsets. `is_cyclic` runs tri-color DFS from the graph start node. `depth_first_search` constructs a `DepthFirstSearch` with one start node. `depth_first_search_as_undirected` wraps a graph in a local adapter whose successors are the chain of original successors and predecessors.

## Dependencies

The module depends on `rustc_index::Idx` and sibling graph algorithm modules.

## Integration Points

It is the primary interface layer that compiler graph analyses implement and consume, including dominators and SCC computation.

## Risks

The dense-index invariant is not enforced by the trait system; bad implementations can panic or produce wrong results. The undirected adapter can yield duplicate neighbors if an edge appears in both successor and predecessor views.

## Test/Build Signals

Signals include graph module unit tests, dominator/SCC/iteration tests, and downstream MIR/borrow-checker analyses using these traits.
