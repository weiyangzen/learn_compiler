# Research: sources/rust/library/alloc/src/collections/btree/node.rs

## Purpose
This is the core unsafe implementation layer for Rust's BTree storage. It defines the raw leaf/internal node layouts, typed node references, handles to key/value slots and edge gaps, insertion/splitting primitives, balancing operations, parent-link maintenance, node deallocation, and marker types used to encode borrow and node-kind state.

## Important APIs/Data Structures
- `LeafNode<K, V>` stores parent metadata, `len`, and `MaybeUninit` key/value arrays.
- `InternalNode<K, V>` is `repr(C)` and embeds `LeafNode` plus child edge pointers; this lets internal nodes be treated through their leaf prefix.
- `BoxedNode<K, V>` is a `NonNull<LeafNode<K, V>>` without destructor semantics.
- `NodeRef<BorrowType, K, V, Type>` carries a node pointer, height, and marker state. Important borrow markers include `Owned`, `Dying`, `Immut`, `Mut`, `ValMut`, and `DormantMut`; node markers are `Leaf`, `Internal`, and `LeafOrInternal`.
- `Handle<Node, Type>` identifies a KV slot or edge index inside a node.
- `BalancingContext` coordinates sibling merge/steal operations around a parent KV.
- `SplitResult` reports insertion splits as left node, promoted KV, and right owned node.
- Helper functions `slice_insert`, `slice_remove`, `slice_shl`, `slice_shr`, and `move_to_slice` move initialized data inside `MaybeUninit` arrays.

## Control Flow
Owned roots are created as leaves, borrowed through `borrow_mut`/`borrow_valmut`, and can be promoted by `push_internal_level` or demoted by `pop_internal_level`. Insertion starts at a leaf edge. If space is available, `insert_fit` shifts suffix elements and writes the KV. If full, `splitpoint` chooses a promoted KV and the destination side for the new element, `split` creates a right node, and `insert_recursing` pushes the promoted KV up through parent nodes, possibly splitting to the root.

Balancing starts from a node or parent KV. `choose_parent_kv` selects a left or right sibling context. `can_merge`, `merge_tracking_*`, `steal_left`, `steal_right`, and bulk steal helpers move KVs, child edges, and parent separator KVs while correcting child parent links. Removal and border fixing in neighboring files depend on these operations.

## Dependencies
This file depends on allocator primitives, `Box`, `Layout`, raw pointers, `MaybeUninit`, and internal `mem` helpers. It deliberately avoids key ordering logic; ordering is supplied by `search.rs`, `remove.rs`, `split.rs`, and public map/set layers.

## Integration Points
Every other listed file uses this module. `navigate.rs` uses traversal, force, edge/KV handles, and dying access. `search.rs` scans `keys()`. `remove.rs` uses leaf removal and balancing. `split.rs` uses `Root` and suffix movement. `set.rs` reaches it mostly through `BTreeMap`. `node/tests.rs` validates layout and parent-link assumptions.

## Risks
This file is the central memory-safety hotspot. Risks include uninitialized reads, double drops, missing parent-link corrections, incorrect height/type casts, stale dormant handles, aliasing through `reborrow_mut`, and allocator/layout mismatches during deallocation. The node layer also relies on uniform tree height and `len` matching initialized key/value/edge counts; it does not enforce sortedness itself.

## Test/Build Signals
Useful signals include `node/tests.rs`, BTree map/set insertion/removal/split tests, Miri, randomized layout testing, panic-in-drop tests, and debug assertions. The x86_64 size test catches representation drift, while back-pointer assertions catch missing `correct_parent_link` calls.
