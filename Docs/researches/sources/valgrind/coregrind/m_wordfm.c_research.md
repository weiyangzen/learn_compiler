# Research: sources/valgrind/coregrind/m_wordfm.c

## Purpose

`m_wordfm.c` implements `WordFM`, an AVL-tree finite map from word-sized keys to word-sized values, plus `WordBag`, a multiset of unboxed words built on top of `WordFM`. It provides ordered lookup, insertion, deletion, bounds queries, cloning, iteration, and bag counting.

## Important APIs and Data Structures

- `AvlNode` stores `key`, `val`, two children, and an AVL balance value.
- `WordFM` stores the AVL root, allocator/deallocator callbacks, optional key comparator, and an explicit iterator stack.
- Public map APIs include `VG_(newFM)()`, `VG_(deleteFM)()`, `VG_(addToFM)()`, `VG_(delFromFM)()`, `VG_(lookupFM)()`, `VG_(findBoundsFM)()`, `VG_(sizeFM)()`, `VG_(initIterFM)()`, `VG_(initIterAtFM)()`, `VG_(nextIterFM)()`, `VG_(doneIterFM)()`, and `VG_(dopyFM)()`.
- AVL helpers include rotations (`avl_swl`, `avl_swr`), insertion/removal rebalancing, root removal, lookup, bounds search, and recursive clone/free.
- `WordBag` wraps a `WordFM` whose values are element counts. APIs include `VG_(newBag)()`, `VG_(deleteBag)()`, `VG_(addToBag)()`, `VG_(elemBag)()`, `VG_(sizeUniqueBag)()`, `VG_(sizeTotalBag)()`, `VG_(delFromBag)()`, `VG_(isEmptyBag)()`, `VG_(isSingletonTotalBag)()`, `VG_(anyElementOfBag)()`, and iterator wrappers.

## Control Flow

Map creation stores caller-provided allocation functions and an optional comparator. Insert allocates a new node, walks the AVL tree by comparator or unsigned word order, replaces an existing value on duplicate keys, or links the new node and rebalances on the way back. Deletion finds the node, removes it with AVL root-removal/rotation logic, returns old key/value if requested, and deallocates the node.

Lookup is iterative and optimized for unsigned unboxed comparisons when no custom comparator is supplied. Bounds lookup walks toward the search key while tracking nearest lower and upper candidates, returning false if the key is actually present. Iteration uses an explicit stack with three visit states per node for in-order traversal, and `initIterAtFM()` seeds the stack at the first key greater than or equal to the requested start key.

`WordBag` operations look up a word's current count, increment or decrement through `VG_(addToFM)()`, delete the key when the count reaches zero, and compute total size by recursively summing node values.

## Dependencies

The file depends on core assertions, memory/string helpers, Valgrind word-sized types, and the public `pub_core_wordfm.h` interface. Allocation ownership is delegated to function pointers supplied by callers.

## Integration Points

`WordFM` is a reusable core container for subsystems needing ordered word-key maps with Valgrind arena allocation. `WordBag` provides compact multiset behavior for subsystems that only need unboxed word counts. Iterators expose sorted traversal according to the map comparator, making the container useful for range-like algorithms and deterministic reporting.

## Risks

AVL balance logic is subtle; rotation or removal mistakes can corrupt ordering or produce deep trees. Iteration assumes the map is not modified between initialization and completion, but this is documented rather than robustly version-checked. `VG_(sizeFM)()` is O(n), not O(1). The iterator stack maximum assumes no more than `2**32` entries and depends on AVL height staying bounded. Duplicate insertion returns true and frees the unused new node, so callers must interpret the return as replacement, not insertion success.

## Test and Build Signals

Useful signals include insertion/deletion sequences that preserve sorted iteration, duplicate-key replacement, custom comparator ordering, deletion of root/leaf/two-child nodes, `findBoundsFM()` around missing keys, cloning with key/value copy callbacks, bag count increments/decrements, and assertion-clean operation under heavy randomized map mutations.
