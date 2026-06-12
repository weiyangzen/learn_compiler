# Research: sources/uclibc-ng/libc/stdlib/malloc/heap_alloc.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc/heap_alloc.c` implements first-fit style allocation from the compact heap free list.

## Important APIs and Data Structures

Important API is `__heap_alloc`, with `struct heap_free_area` nodes, requested-size adjustment, and link/delete helpers from `heap.h`.

## Control Flow

The function scans free areas, finds a sufficiently large block, removes or shrinks that free-area node, writes back the actual allocated size, and returns the block base.

## Dependencies

Direct dependencies: `<stdlib.h>`, `"heap.h"`

## Integration Points

It is the allocation primitive used by `malloc.c` and internal heaps such as optional mmap-block metadata storage.

## Risks

Risks include fragmentation, free-list ordering bugs, and returning blocks too small to hold allocator metadata when later freed.

## Test and Build Signals

Signals are allocation/free stress tests, size-class boundary tests, and heap debug checks.
