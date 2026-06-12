# Research: sources/rust/compiler/rustc_data_structures/src/graph/tests.rs

## Purpose

`graph/tests.rs` defines `TestGraph`, a dense directed graph fixture used by graph algorithm unit tests.

## Important APIs/Data Structures

- `TestGraph` stores `num_nodes`, `start_node`, and `FxHashMap` maps for successors and predecessors.
- `TestGraph::new` computes the node count from the start node and all edge endpoints.
- It implements `DirectedGraph`, `StartNode`, `Predecessors`, and `Successors` for `usize` nodes.

## Control Flow

Construction scans edge pairs, updates the maximum node ID, and fills successor and predecessor maps. Trait methods return the dense node count, configured start node, or cloned iterators over adjacency lists, defaulting to empty vectors for nodes without entries.

## Dependencies

The fixture depends on parent graph traits, `FxHashMap`, and `std::cmp::max`.

## Integration Points

It is a test-only support module included by `graph/mod.rs` and used by dominator, iteration, and SCC tests.

## Risks

Because adjacency storage is hash-map based, tests should avoid relying on map iteration order; successor vector order follows edge insertion order for a given source. The fixture assumes dense numeric nodes from zero to max endpoint.

## Test/Build Signals

Signals are all graph algorithm tests compiling and passing with this fixture.
