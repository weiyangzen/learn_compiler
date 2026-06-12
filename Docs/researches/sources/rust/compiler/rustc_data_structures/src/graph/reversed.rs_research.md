# Research: sources/rust/compiler/rustc_data_structures/src/graph/reversed.rs

## Purpose

`graph/reversed.rs` defines a lightweight view that reverses graph edge direction by swapping predecessor and successor queries.

## Important APIs/Data Structures

- `ReversedGraph<G>` stores `inner: G` and derives `Clone`, `Copy`, and `Debug`.
- `ReversedGraph::new` constructs the wrapper.
- It implements `DirectedGraph` by forwarding `num_nodes`.
- It implements `Successors` when the inner graph has `Predecessors`.
- It implements `Predecessors` when the inner graph has `Successors`.

## Control Flow

Calls to `successors` on the reversed view delegate to `inner.predecessors`, and calls to `predecessors` delegate to `inner.successors`. The wrapper deliberately does not implement `StartNode` because reversing a graph does not imply a valid start node.

## Dependencies

It depends on the parent graph traits.

## Integration Points

Useful for analyses that need reverse reachability or reverse SCC/DAG traversal while reusing the same graph data structure.

## Risks

Consumers needing a start node must supply one separately or use another wrapper. If the inner graph's predecessor relation is not consistent with its successor relation, the reversed view exposes that inconsistency directly.

## Test/Build Signals

Signals are indirect through graph algorithms run on reversed views and builds checking trait bounds for successor/predecessor forwarding.
