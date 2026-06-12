# Research: sources/rust/compiler/rustc_data_structures/src/graph/vec_graph/mod.rs

## Purpose
`VecGraph` provides a compact directed graph representation for callers that already have dense node indices. It stores adjacency lists in flat vectors rather than per-node heap allocations, with an optional `BR` const parameter that doubles the index space to store reverse edges for predecessor queries.

## Important APIs/Data Structures
The main type is `VecGraph<N: Idx, const BR: bool = false>`, backed by `IndexVec<N, usize>` for edge-list starts and `Vec<N>` for edge targets. Public construction is `VecGraph::new(num_nodes, edge_pairs)`. It exposes slice-returning inherent `successors` and, for `VecGraph<N, true>`, `predecessors`. It implements `DirectedGraph`, `NumEdges`, `Successors`, and `Predecessors`.

## Control Flow
Construction sorts edges by source, calls `create_index` to fill forward adjacency ranges, and optionally re-sorts by target to append back-reference ranges. `create_index` extends targets first, then pads `node_starts` so each node range is available through `node_starts[n]..node_starts[n + 1]`.

## Dependencies
The module depends on `rustc_index::{Idx, IndexVec}` and graph traits from `crate::graph`.

## Integration Points
The graph traits let this type plug into generic traversal code such as depth-first search. The `BR` specialization allows algorithms requiring predecessors without changing the forward-only representation.

## Risks
`new` assumes `num_nodes` covers all node indices in `edge_pairs`; later access asserts indices are in range. The back-reference layout is compact but subtle: `node_starts` has a doubled logical node domain when `BR` is enabled.

## Test/Build Signals
Local tests in `tests.rs` verify node counts, successor/predecessor slices, and integration with `graph::depth_first_search`.
