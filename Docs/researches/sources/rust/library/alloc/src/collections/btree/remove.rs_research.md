# Research: sources/rust/library/alloc/src/collections/btree/remove.rs

## Purpose
This file implements key/value removal from a BTree while preserving structural occupancy and returning a leaf-edge position suitable for continued traversal. It is a narrow bridge between search results and the lower-level node balancing machinery.

## Important APIs/Data Structures
- `Handle<NodeRef<Mut, K, V, LeafOrInternal>, KV>::remove_kv_tracking` is the public internal entry point for removing a found KV.
- `remove_leaf_kv` removes a KV directly from a leaf and repairs underfull nodes.
- `remove_internal_kv` removes a KV from an internal node by replacing it with an adjacent leaf KV.
- The code uses `BalancingContext`, `LeftOrRight`, `merge_tracking_child_edge`, `steal_left`, `steal_right`, `fix_node_and_affected_ancestors`, and `MIN_LEN`.

## Control Flow
Removal dispatches by forcing the handle to `Leaf` or `Internal`. A leaf removal calls `Handle::remove`, checks whether the leaf is below `MIN_LEN`, then chooses an adjacent parent separator KV. If a sibling can merge, the leaf and sibling merge with the parent separator; otherwise one KV is stolen from a larger sibling. The resulting edge is cast back to a leaf edge, and ancestors are fixed recursively. If the internal root becomes empty, the caller-supplied closure is invoked so the map can pop the root level.

Internal KV removal prefers the left adjacent leaf KV. It descends to the last leaf edge in the left subtree, removes the predecessor KV using the leaf path, then walks forward from the resulting hole to locate the original internal separator and replace it.

## Dependencies
The file depends on `map::MIN_LEN`, allocator cloning, and `node.rs` primitives. It also relies on fix logic from the BTree fix module through methods implemented on `NodeRef`, though that module is outside this work item.

## Integration Points
Map removal, set `remove`, set `take`, cursor removal, extract-if, and pop-first/pop-last ultimately depend on this logic via `BTreeMap`. `navigate.rs` benefits from the returned leaf edge because iterators and cursors can continue after a removal without restarting from the root.

## Risks
The main risks are underflow repair mistakes, stale handles after merge/steal, and incorrect root-empty handling. The internal-removal path is especially subtle because the target internal KV may move while the predecessor leaf KV is removed and ancestors are rebalanced. Allocator cloning must match every merge that deallocates a sibling.

## Test/Build Signals
Signals include public map/set removal tests, pop-first/pop-last, extract-if panic/leak tests, cursor remove tests, and randomized split/remove scenarios. Debug assertions on child lengths before merge/steal are important local checks. Miri is valuable because removal combines raw pointer handles, deallocation, and panic-sensitive drop behavior.
