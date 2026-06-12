# Research: sources/uclibc-ng/libc/stdlib/malloc/heap_free.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc/heap_free.c` implements returning memory ranges to the compact heap free list.

## Important APIs and Data Structures

Important API is `__heap_free`, using `struct heap_free_area`, address-ordered insertion, coalescing helpers, and heap granularity macros.

## Control Flow

The function adjusts the freed range to heap granularity, finds neighboring free areas, merges with adjacent nodes when possible, or inserts a new free-area node in address order.

## Dependencies

Direct dependencies: `<stdlib.h>`, `"heap.h"`

## Integration Points

It integrates with `free`, `realloc shrink`, `malloc heap extension`, `and memalign` block splitting.

## Risks

Risks include coalescing non-adjacent ranges, losing small fragments, overlapping free areas, and corrupting the address-sorted free list.

## Test and Build Signals

Signals are allocate/free/coalesce tests and `HEAP_DEBUGGING` validation after every free path.
