# Research: sources/valgrind/include/pub_tool_poolalloc.h

## Purpose

`pub_tool_poolalloc.h` declares a simple pool allocator for many same-sized elements. It reduces overhead and improves speed compared with individually allocating each element.

## Important APIs and Data Structures

`PoolAlloc` is opaque. `VG_(newPA)` creates a pool allocator for fixed-size elements using caller-provided no-fail allocation and free functions. `VG_(allocEltPA)` allocates one element, `VG_(freeEltPA)` returns one element to the pool, `VG_(deletePA)` frees all pool memory, `VG_(addRefPA)` and `VG_(releasePA)` manage shared-pool references, and `VG_(sizePA)` reports total managed elements.

## Control Flow

A caller creates a pool, repeatedly allocates and frees individual elements, and eventually deletes or releases the pool. Freed elements return to a free list for reuse, but underlying pools are not released until the allocator itself is deleted or its reference count reaches zero.

## Dependencies

It includes `pub_tool_basics.h` for `UWord`, allocator callbacks, and primitive types. It is commonly backed by `VG_(malloc)` and `VG_(free)`.

## Integration Points

Pool allocation is used by higher-level containers such as pool-backed OSets and any tool structure with many small uniform nodes. The reference counter supports sharing one pool across multiple data structures.

## Risks

The allocator handles fixed-size elements only. Returning an element to the wrong pool or freeing memory not allocated by the pool is invalid. Pool memory is retained even when all elements are free, so long-lived pools can hold peak memory until deletion. Reference counting is caller-managed.

## Test and Build Signals

Signals include allocation/free reuse tests, pool growth tests, reference-count release-to-delete behavior, `sizePA` accounting, and leak checks confirming deletion frees underlying pools.
