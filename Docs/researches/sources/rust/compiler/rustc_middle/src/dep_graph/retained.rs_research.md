# Research: sources/rust/compiler/rustc_middle/src/dep_graph/retained.rs

## Purpose

This file implements an optional in-memory copy of the current session dependency graph for debugging and testing. Normal dep graph operation streams nodes to disk and avoids retaining the full graph in memory; `RetainedDepGraph` exists only when `-Zquery-dep-graph` is enabled.

## Important APIs and Data Structures

- `RetainedDepGraph`: contains `inner: LinkedGraph<DepNode, ()>` and `indices: FxHashMap<DepNode, NodeIndex>`.
- `RetainedDepGraph::new`: preallocates graph capacity based on previous node count.
- `RetainedDepGraph::push`: inserts a source node at a known `DepNodeIndex` and adds outgoing edges.
- `nodes`: returns all retained dep nodes.
- `edges`: returns all retained source/target dep node pairs.
- `transitive_predecessors`: returns nodes that can reach a given node using incoming traversal.

## Control Flow

`GraphEncoder` creates a retained graph only when requested by session options. Each encoded node calls `push` with its current index, node key, and edge indices. Query/debug callers can later access the retained graph through `DepGraph::with_retained_dep_graph` and inspect nodes, edges, or transitive predecessors.

## Dependencies

The file depends on `rustc_data_structures::graph::linked_graph`, `FxHashMap`, and dep graph node/index types.

## Integration Points

`serialized.rs` owns the optional `RetainedDepGraph` inside `GraphEncoder` and updates it while encoding nodes. `DepGraph::with_retained_dep_graph` exposes read access to clients. Debugging tools and tests that need graph topology use this retained representation instead of the streaming on-disk encoding.

## Risks

The retained graph assumes `DepNodeIndex` values can be used as `LinkedGraph` node indices. If encoded indices are sparse because of thread batch allocation, the linked graph must tolerate explicit index insertion. This path is intentionally optional because retaining all nodes and edges can be expensive for large compilations.

## Test and Build Signals

The relevant signal is running with `-Zquery-dep-graph` and verifying graph inspection APIs. Normal incremental builds should not allocate this graph. Tests should check that `nodes`, `edges`, and `transitive_predecessors` reflect encoded graph edges.
