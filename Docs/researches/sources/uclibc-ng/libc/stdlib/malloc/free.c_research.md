# Research: sources/uclibc-ng/libc/stdlib/malloc/free.c

## Purpose

`sources/uclibc-ng/libc/stdlib/malloc/free.c` implements `free` for the compact uClibc malloc heap.

## Important APIs and Data Structures

Important APIs and structures are `free`, `__free_to_heap`, `MALLOC_BASE`, `MALLOC_SIZE`, `__heap_free`, `__malloc_mmapped_blocks`, `and optional heap locks. The file must interpret allocator headers created by malloc and memalign`.

## Control Flow

The public `free` returns on null, maps the user pointer to its base block and size, then frees into the appropriate heap. For mmap-tracked no-MMU cases it also updates the malloc memory-block list and may release or retain mapped regions depending on platform configuration.

## Dependencies

Direct dependencies: `<stdlib.h>`, `<unistd.h>`, `<sys/mman.h>`, `"malloc.h"`, `"heap.h" It shares allocator invariants with malloc.h and free-list operations from heap.h`.

## Integration Points

It integrates with every allocation API that returns malloc-managed memory and with heap coalescing in `heap_free.c`.

## Risks

Risks include double-free corruption, freeing non-malloc pointers, stale mmap tracking entries, lock recursion, and mismatched header interpretation for aligned allocations.

## Test and Build Signals

Signals are allocator tests for null free, repeated allocate/free cycles, coalescing behavior, no-MMU mmap tracking, and debug heap validation.
