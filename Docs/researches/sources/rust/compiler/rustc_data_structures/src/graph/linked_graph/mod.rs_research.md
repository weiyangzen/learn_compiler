# Research: sources/rust/compiler/rustc_data_structures/src/graph/linked_graph/mod.rs

## Purpose

`graph/linked_graph/mod.rs` implements an older labelled graph container with flat node/edge storage and per-node linked lists for incoming and outgoing edges.

## Important APIs/Data Structures

- `LinkedGraph<N, E>` stores `IndexVec<NodeIndex, Node<N>>` and `Vec<Edge<E>>`.
- `Node` stores two first-edge indices and optional node data.
- `Edge` stores two next-edge links, source, target, and edge data.
- Index/direction types: `NodeIndex`, `EdgeIndex`, `Direction`, `OUTGOING`, `INCOMING`, and `INVALID_EDGE_INDEX`.
- APIs cover adding nodes/edges, enumerating, adjacent edge iteration, successor/predecessor iteration, postorder, and DFS traversal.

## Control Flow

Nodes are ensured lazily so adding an edge can create placeholder endpoint nodes. Each new edge records the current first outgoing edge from the source and first incoming edge from the target as its next links, then becomes the new first edge for both endpoint lists. Iterators follow the linked-list indices for a chosen direction. DFS and postorder use `DenseBitSet` to avoid revisiting nodes.

## Dependencies

It depends on `rustc_index` indexed vectors/bitsets, `Idx`, `Debug`, and `tracing::debug`.

## Integration Points

The module is retained for diagnostic/debugging code that needs labelled graph storage, though comments recommend `VecGraph` or custom graph implementations for new code.

## Risks

The graph does not support edge/node removal, so linked lists never compact. Placeholder nodes can have `None` data if edges are added before explicit node data. It predates the shared graph traits and therefore does not directly integrate with generic algorithms unless adapted.

## Test/Build Signals

Signals are the linked-graph unit tests for node/edge enumeration and adjacent traversal, plus any diagnostic code that still uses this graph.
