# Research: sources/valgrind/coregrind/m_oset.c

## Purpose

`m_oset.c` implements Valgrind's generic ordered set as an AVL tree. It supports arbitrary element keys through a comparator and key offset, plus a fast UWord-key specialization. It also offers optional node pooling for efficient allocation and an in-order iterator stored inside each set.

## Important APIs/data structures

- `OSetNode` stores AVL metadata: left/right child pointers, balance byte, padding, and `OSET_MAGIC`.
- `OSet`/`AvlTree` stores key offset, comparator, allocator/free callbacks, optional `PoolAlloc`, element count, root, and iterator stack arrays.
- `VG_(OSetGen_Create)` and `VG_(OSetGen_Create_With_Pool)` create generic sets; `VG_(OSetWord_Create)` creates the UWord fast path.
- `VG_(OSetGen_EmptyClone)` clones configuration without elements, sharing a pool allocator by reference count when present.
- `VG_(OSetGen_AllocNode)` and `VG_(OSetGen_FreeNode)` allocate/free user element storage with hidden AVL metadata before it.
- Insert/lookup/remove APIs include `VG_(OSetGen_Insert)`, `VG_(OSetWord_Insert)`, `VG_(OSetGen_Lookup)`, `VG_(OSetGen_LookupWithCmp)`, `VG_(OSetGen_Contains)`, `VG_(OSetWord_Contains)`, `VG_(OSetGen_Remove)`, and `VG_(OSetWord_Remove)`.
- Iteration APIs include `VG_(OSetGen_ResetIter)`, `VG_(OSetGen_ResetIterAt)`, `VG_(OSetGen_Next)`, and word variants.

## Control flow

Creation records key/comparator and allocator policy, clears the iterator stack, and optionally creates a `PoolAlloc` for nodes rounded to pointer alignment. User code must allocate elements through `VG_(OSetGen_AllocNode)`, which places `OSetNode` metadata immediately before the returned element pointer and stamps `OSET_MAGIC`.

Insertion resets child links and balance, then recursively descends by key comparison. After adding the node, it propagates height changes upward and uses left/right rotations plus `avl_nasty` for double-rotation balance repair. Duplicate inserts assert.

Lookup follows comparator-specific or fast UWord comparisons down the tree. Removal first looks up the node, then recursively removes it, using `avl_removeroot` to replace two-child roots with an in-order predecessor/successor chosen by balance. Insert/remove reset `stackTop` so existing iterators cannot continue with stale state.

Iteration uses explicit stack entries tagged 1, 2, or 3 to perform incremental in-order traversal. `VG_(OSetGen_ResetIterAt)` searches from root and pushes enough ancestors so the next call returns the smallest key greater than or equal to the requested key.

## Dependencies

The module depends on core basics, libc memory helpers, assertions, printing, public OSet declarations, and `m_poolalloc.c` through `pub_core_poolalloc.h`. All element storage goes through caller-provided `Alloc_Fn_t`/`Free_Fn_t`, or through the pool allocator built from those callbacks.

## Integration points

- `m_redir.c` uses OSet as the active redirection map keyed by the first word of `Active`.
- Other core maps can use generic keys with a comparator and key offset.
- Pool-backed OSets share a `PoolAlloc` across empty clones using `VG_(addRefPA)`/`VG_(releasePA)`.
- The hidden metadata contract means callers must not allocate nodes manually and must free removed nodes through `VG_(OSetGen_FreeNode)`.

## Risks

- The iterator is non-reentrant and stored on the set; nested iteration over one set will corrupt traversal state.
- `STACK_MAX` is fixed at 32 and assumes AVL height for at most `2**32` entries.
- The fast comparator assumes the first word of each element is the key and bypasses magic checks in the hot lookup path.
- Duplicate keys assert rather than replacing existing elements.
- User element alignment is only word alignment because metadata precedes the payload.
- Corruption immediately before or after the element is caught by magic checks only on paths that call checked helpers.

## Test/build signals

Tests should cover generic and word create/destroy, insert ordering, duplicate assertion behavior, lookup and contains, remove cases for leaf/one-child/two-child roots, iterator full traversal, `ResetIterAt` lower-bound behavior, empty clone semantics, and pool allocator sharing/release. Build warnings are sensitive to pointer-size padding and the fixed node metadata layout.
