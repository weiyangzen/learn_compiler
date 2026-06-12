# Research: sources/rust/library/alloc/src/collections/btree/navigate.rs

## Purpose
This file implements in-tree navigation for the BTree node layer. It turns root, node, and edge handles into forward/backward leaf-edge cursors, range delimiters, destructive traversal for dropping/owning iterators, and diagnostic tree walks. The logic is intentionally below the public `BTreeMap`/`BTreeSet` APIs and operates on `NodeRef`/`Handle` primitives from `node.rs`.

## Important APIs/Data Structures
- `LeafRange<BorrowType, K, V>` stores concrete front/back leaf edge handles for bounded range iteration.
- `LazyLeafRange<BorrowType, K, V>` stores either a root not yet descended or a concrete edge, delaying descent for whole-tree iterators.
- `LazyLeafHandle` is the root-or-edge state used by `LazyLeafRange`.
- `Position` models callbacks from `visit_nodes_in_order`: leaf node, internal node, or internal key/value separator.
- `NodeRef::{range_search, full_range, first_leaf_edge, last_leaf_edge, lower_bound, upper_bound}` expose range and cursor entry points.
- `Handle<Leaf, Edge>::next_kv` and `next_back_kv` climb through ancestors to find neighboring key/value handles.
- `deallocating_next_unchecked`, `deallocating_next_back_unchecked`, and `deallocating_end` support consuming/destructive traversal of dying trees.

## Control Flow
Range search starts at a `NodeRef<LeafOrInternal>` and calls `search_tree_for_bifurcation` from `search.rs`. If no bifurcation exists, it returns an empty `LeafRange`; otherwise it descends the lower and upper child edges in parallel until both are leaf edges. Iteration advances by replacing the current edge with the edge on the other side of the returned KV.

Whole-tree iteration uses `LazyLeafRange`: the first `next` or `next_back` lazily descends the root to the first or last leaf edge. Neighbor lookup then repeatedly tries the adjacent KV inside the current node and, at node borders, ascends until an ancestor separator KV or the root boundary is found.

Destructive traversal mirrors normal iteration but deallocates nodes once their border is consumed. `deallocating_end` cleans up the remaining path once front and back traversal have met.

## Dependencies
The file depends on `node.rs` for `NodeRef`, `Handle`, marker types, and `ForceResult`; on `search.rs` for `SearchBound`; and on `mem.rs` helper replacement utilities. Allocator support is needed only for dying-tree deallocation.

## Integration Points
Map and set iterators, range iterators, extract/drain-like operations, cursor bounds, and split length calculations all depend on this navigation layer. `set.rs` mostly receives these through the `BTreeMap` facade, while `split.rs` uses `calc_length` from this file via `NodeRef::visit_nodes_in_order`.

## Risks
The primary risk is aliasing: mutable/value-mutable range handles intentionally duplicate traversal state and rely on callers not to visit a KV twice. Dying traversal can leave parent edges dangling by design. Off-by-one edge movement is also high risk because leaf edges represent gaps rather than child pointers. Any change must preserve the invariant that `front` and `back` are both absent or both present.

## Test/Build Signals
Direct coverage comes through BTree map/set iterator, range, cursor, drop, split, and panic-safety tests. `node/tests.rs` uses `visit_nodes_in_order` indirectly for tree dumps. Useful validation signals are ordered iteration in both directions, exact iterator lengths, range panic messages, Miri runs for aliasing, and leak/drop accounting around destructive iteration.
