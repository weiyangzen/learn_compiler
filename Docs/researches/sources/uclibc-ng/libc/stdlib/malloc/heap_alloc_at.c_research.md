# Research: sources/uclibc-ng/libc/stdlib/malloc/heap_alloc_at.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc/heap_alloc_at.c` implements targeted allocation from a specific heap address.

## Important APIs and Data Structures

Important API is `__heap_alloc_at`, operating on `struct heap_free_area` lists and size/alignment macros from `heap.h`.

## Control Flow

The function scans free areas for one that covers the requested address range, carves the requested bytes out of that free area, repairs or splits free-list nodes, and returns the amount actually allocated.

## Dependencies

Direct dependencies: `<stdlib.h>`, `"heap.h"`

## Integration Points

It integrates with `realloc` growth-in-place and any allocator path that needs to reserve memory adjacent to an existing block.

## Risks

Risks include incorrect overlap tests, free-list corruption when splitting at boundaries, and returning partial allocation sizes that callers misinterpret.

## Test and Build Signals

Signals are heap unit tests or allocator stress cases where `realloc` expands into adjacent free space.
