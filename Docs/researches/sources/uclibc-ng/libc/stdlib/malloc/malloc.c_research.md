# Research: sources/uclibc-ng/libc/stdlib/malloc/malloc.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc/malloc.c` implements the compact uClibc `malloc` allocator front end and its heap-extension path.

## Important APIs and Data Structures

Important data structures include `struct heap_free_area *__malloc_heap`, optional `__malloc_heap_lock`, optional `__malloc_mmapped_blocks`, and helper `__malloc_from_heap`. Macros from `malloc.h` and `heap.h` define headers, alignment, locking, page rounding, and debug hooks.

## Control Flow

The allocator adjusts zero-size requests, rejects impossible sizes, tries `__heap_alloc`, extends the heap with `sbrk` or `mmap`, frees the new system block into the heap, retries allocation, records block size with `MALLOC_SETUP`, and returns the user pointer or `ENOMEM`.

## Dependencies

Direct dependencies: `<stdlib.h>`, `<unistd.h>`, `<errno.h>`, `<sys/mman.h>`, `"malloc.h"`, `"heap.h"` It depends on heap internals and platform gates for MMU, broken munmap, sbrk, threads, and debugging.

## Integration Points

It is the root integration point for the lightweight malloc family: `calloc`, `realloc`, `memalign`, `valloc`, `and free` all rely on its header and heap conventions.

## Risks

Risks include alignment mistakes after `sbrk`, recursive allocation while tracking mmap blocks, lock ordering problems, integer overflow on header addition, and platform divergence between MMU and no-MMU builds.

## Test and Build Signals

Signals are malloc-family object builds under different config gates, allocator stress tests, OOM tests, and debug builds with `MALLOC_DEBUGGING` and `HEAP_DEBUGGING` enabled.
