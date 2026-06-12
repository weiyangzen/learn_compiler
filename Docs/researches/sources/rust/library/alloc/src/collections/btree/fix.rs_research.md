# Research: sources/rust/library/alloc/src/collections/btree/fix.rs

## Purpose

This file contains BTree repair routines that restore occupancy invariants after deletion, splitting, appending, or border-focused operations. It stocks up underfull nodes by stealing from siblings, merging nodes, shrinking empty top levels, and fixing left or right borders.

## Important APIs/data structures

- `NodeRef<Mut, K, V, LeafOrInternal>::fix_node_through_parent` repairs one underfull node through its parent.
- `fix_node_and_affected_ancestors` repeats that repair up the ancestor chain and reports whether the root became empty.
- `Root::fix_top` removes empty internal root levels while preserving an empty leaf for an empty tree.
- `Root::fix_right_border` and `Root::fix_left_border` repair underfull nodes along one outer edge and then shrink the top if needed.
- `Root::fix_right_border_of_plentiful` fixes the append-oriented case where non-border nodes can lend enough elements.
- KV handle helpers `fix_left_border_of_left_edge` and `fix_right_border_of_right_edge` walk down the corresponding border.
- Internal KV helpers `fix_left_child` and `fix_right_child` merge or steal enough items to make a child safe for further descent.

## Control flow

For a possibly underfull node, `fix_node_through_parent` first returns success if `len >= MIN_LEN`. Otherwise it chooses a parent separator on the left or right. If the sibling pair can merge, it merges and returns the now-shrunk parent for recursive repair; otherwise it bulk-steals enough elements from the sibling. If the node is the root, an empty root is reported as `Err`. Border repair starts by trimming empty top levels, descends along the leftmost or rightmost KV handles, fixes each child before descending further, and trims the top again afterward.

## Dependencies

The file depends on `core::alloc::Allocator`, `super::map::MIN_LEN`, `super::node::ForceResult`, `LeftOrRight`, `Handle`, `NodeRef`, `Root`, and node marker types. It relies on node operations such as `choose_parent_kv`, `can_merge`, `merge_tracking_parent`, `merge_tracking_child`, `bulk_steal_left`, `bulk_steal_right`, `first_kv`, `last_kv`, `force`, and child navigation.

## Integration points

These helpers are called by BTree map/set mutation paths after operations that can leave nodes underfull. `append.rs` specifically calls `fix_right_border_of_plentiful` after bulk right-side insertion. Removal and split/append logic depend on these routines to preserve minimum occupancy, equal leaf depth, and valid root shape.

## Risks

The routines assume only the current node or border path may be underfull; entering with unexpected underfull ancestors can panic or leave invariants broken. Merge versus steal decisions must preserve separator ordering and child heights. Allocator cloning is required for merge operations that may allocate or manipulate root levels. Debug assertions encode important preconditions such as sibling lengths being at least `MIN_LEN`.

## Test/build signals

Good validation should include deletion cases that underflow leaves and internal nodes, repeated ancestor merges up to an empty root, left and right border repairs, append-created right-border shortages, and invariant checks after every operation. Debug builds provide assertions for child lengths during border repair; release builds still rely on callers upholding the documented preconditions.
