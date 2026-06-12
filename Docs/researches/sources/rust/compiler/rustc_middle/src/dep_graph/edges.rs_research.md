# Research: sources/rust/compiler/rustc_middle/src/dep_graph/edges.rs

## Purpose

This file defines `EdgesVec`, the compact edge-list container used while building current-session dependency graph nodes. It stores dep node indices and tracks the maximum index seen so serialization can choose the smallest fixed byte width for that node's edges.

## Important APIs and Data Structures

- `EdgesVec`: contains `max: u32` and `edges: SmallVec<[DepNodeIndex; 8]>`.
- `EdgesVec::new`: constructs an empty list.
- `EdgesVec::push`: appends a `DepNodeIndex` and updates the running max.
- `EdgesVec::max_index`: returns the largest edge index as a `u32`.
- `Deref<Target = [DepNodeIndex]>`: lets callers treat the container as a slice.
- `FromIterator` and `Extend`: build or append edge lists while preserving the running max.

The `Hash` implementation hashes only the edge sequence, not the cached max, preserving semantic equality with the underlying edge list.

## Control Flow

Callers create an `EdgesVec`, push dependency indices as reads are recorded, and pass it to graph encoding. Serialization uses `edges.max_index()` to determine bytes per edge index and `edges.iter()` to emit edge data. `FromIterator` and `Extend` route through `push`, so the max remains correct.

## Dependencies

The file depends on `DepNodeIndex` from the dep graph module and `smallvec::SmallVec` for inline storage of common short edge lists.

## Integration Points

`TaskDeps` uses `EdgesVec` to store canonical read dependencies. `CurrentDepGraph::alloc_new_node`, `GraphEncoder::send_new`, and `NodeInfo::encode` consume it during graph serialization. Anonymous task hashing also hashes `EdgesVec` contents when deriving an anonymous dep node fingerprint.

## Risks

Correctness depends on every insertion using `push` or `extend`; direct mutation of the internal `SmallVec` would desynchronize `max`, but the field is private. Duplicate handling is not done here; `TaskDeps` is responsible for avoiding duplicate reads. The inline capacity is a performance tradeoff and should be changed only with profiling evidence.

## Test and Build Signals

Dep graph serialization tests and incremental builds exercise `max_index` indirectly through byte-width encoding. A wrong max would decode bad edge indices or truncate dependencies. Unit-style coverage could compare `EdgesVec` built via `push`, `extend`, and `collect` for identical max and slice contents.
