# Research: sources/valgrind/coregrind/m_poolalloc.c

## Purpose

`m_poolalloc.c` implements a simple fixed-size element pool allocator. It amortizes allocation cost by allocating large pools, linking all elements onto an internal free list, and returning/recycling elements one at a time.

## Important APIs/data structures

- `PoolAlloc` stores a reference count, element size, elements per pool, allocator/free callbacks, cost centre, an `XArray` of pool pointers, and `nextFree`.
- `VG_(newPA)` creates a pool allocator for word-aligned fixed-size elements.
- `VG_(deletePA)` frees all backing pools, deletes the pool list, and frees the allocator object.
- `pal_add_new_pool` allocates a new backing pool and links every element into the free list using the first word of each element as a next pointer.
- `VG_(sizePA)` reports total capacity, not currently allocated element count.
- `VG_(allocEltPA)` pops an element from the free list, allocating a new pool if needed.
- `VG_(freeEltPA)` pushes an element back onto the free list.
- `VG_(addRefPA)` and `VG_(releasePA)` manage shared ownership, deleting when the count reaches zero.

## Control flow

Creation validates that element size is word-aligned and at least one word, requires at least 100 elements per pool, records callbacks, and creates an `XArray` to remember every pool block. Allocation checks `nextFree`; when empty, `pal_add_new_pool` allocates `elemSzB * nPerPool` bytes, walks elements backwards, stores the previous `nextFree` pointer in each element's first word, updates `nextFree`, and records the pool in the `XArray`. Freeing an element performs the same first-word link operation to put it back at the list head.

Reference counting is external: new allocators start with `nrRef == 0`; clients must call `VG_(addRefPA)` for each owner and `VG_(releasePA)` to drop ownership. `VG_(deletePA)` asserts that the reference count is already zero.

## Dependencies

The module depends on core basics, libc memory helpers, assertions, `XArray` for storing pool roots, and public pool allocator declarations. It relies entirely on caller-provided allocation and free callbacks.

## Integration points

- `m_oset.c` can use `PoolAlloc` to allocate OSet nodes efficiently and share a pool across cloned empty sets.
- Pool memory accounting and allocation cost centres are delegated to the supplied callbacks, commonly Valgrind arena allocators.
- `XArray` is the only metadata container for freeing all pools at deletion time.

## Risks

- Elements must be large enough and aligned because the allocator overwrites the first word while an element is free.
- There is no double-free or ownership validation; freeing a foreign or already-free element corrupts the free list.
- `VG_(sizePA)` is capacity only and can be mistaken for live allocation count.
- The minimum `nPerPool >= 100` is asserted, so tiny pools are not supported.
- Reference counting is manual; forgetting `addRefPA` or `releasePA` leaks or asserts.

## Test/build signals

Tests should cover creation assertions for invalid sizes/counts, first allocation creating a pool, reuse after free, capacity growth across multiple pools, `sizePA` capacity reporting, and reference-count deletion behavior. Pool users should run under allocator sanity checks because free-list corruption is otherwise local and silent until reuse.
