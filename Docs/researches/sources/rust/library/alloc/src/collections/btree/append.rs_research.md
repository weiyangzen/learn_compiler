# Research: sources/rust/library/alloc/src/collections/btree/append.rs

## Purpose

This file implements bulk right-side insertion into a BTree root. It is used when appending sorted key-value pairs to the end of an existing tree while tracking length incrementally so partially appended elements are not leaked if iteration panics.

## Important APIs/data structures

- `impl<K, V> Root<K, V>` adds `pub(super) fn bulk_push<I, A>(&mut self, iter, length, alloc)`.
- `Root`, `node::CAPACITY`, node handles, `push_internal_level`, `last_leaf_edge`, and `push` form the insertion machinery.
- The caller-owned `length: &mut usize` is incremented after each successful key-value insertion.
- `Allocator + Clone` is required because creating new roots/internal levels needs allocator values at multiple points.

## Control flow

The method starts at the current rightmost leaf. For each `(key, value)`, it pushes directly if the current leaf has capacity. If full, it ascends until it finds an ancestor with room; if no ancestor has room, it creates a new root internal level. It then creates a right subtree at the correct height, pushes the key/value plus right subtree into the open node, descends back to the rightmost leaf, and increments length. After all input is processed, it calls `fix_right_border_of_plentiful` to repair underfull right-border nodes created by the append shape.

## Dependencies

The file depends on `core::alloc::Allocator`, `super::node::{self, Root}`, and BTree node navigation/balancing methods defined elsewhere in the BTree module. It specifically relies on node capacity constants, typed/erased node references, parent ascent, and root level manipulation.

## Integration points

`bulk_push` supports higher-level BTree append or sorted bulk-build paths. Its right-edge-only strategy assumes input keys belong at the logical end of the tree. The length side channel integrates with map/set ownership accounting so panic during iterator advancement does not lose already inserted elements.

## Risks

Correctness depends on the input being ordered for end insertion and on constructing right subtrees with exactly the required height. Length must be incremented only after insertion succeeds. Panic safety is tied to this length accounting and allocator cloning. A balancing bug at the right border could leave nodes underfull or violate BTree height invariants.

## Test/build signals

Relevant tests should append enough sorted elements to fill leaves, internal nodes, and force a new root; test panic during iteration; and verify final tree ordering, length, and BTree invariants. The final `fix_right_border_of_plentiful` call is the main postcondition signal for balancing.
