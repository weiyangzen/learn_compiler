# Research: sources/newlib-cygwin/newlib/libc/stdlib/nano-mallocr.c

## Purpose
Implements Newlib's compact "nano" allocator family for `malloc`, `free`, `calloc`, `realloc`, alignment allocation, mallinfo, and related APIs, selected by compile-time `DEFINE_*` macros.

## Important APIs/Data Structures
The central metadata type is `struct malloc_chunk { long size; struct malloc_chunk *next; }`. Global allocator state is `free_list`, `sbrk_start`, and `current_mallinfo` when the corresponding sections are compiled. Public/reentrant names are mapped through macros such as `nano_malloc` to `_malloc_r` in libc builds.

## Control Flow
`nano_malloc` aligns and sizes requests, first-fits the sorted free list, splits usable leftovers, or extends the heap with `_sbrk_r`. `nano_free` inserts chunks in address order and coalesces adjacent blocks. `nano_calloc` checks multiplication and zeroes memory. `nano_realloc` reuses sufficiently close sizes or allocates/copies/frees. `nano_memalign` over-allocates, aligns, and frees front or tail fragments when possible.

## Dependencies
Uses `_sbrk_r`, `__malloc_lock`, `__malloc_unlock`, `_REENT_ERRNO`, `<malloc.h>`, `<stdint.h>`, `<errno.h>`, `memset`, and `memcpy`. Non-libc builds map the same logic to plain libc names and global `errno`.

## Integration Points
This file is compiled multiple ways by defining `DEFINE_MALLOC`, `DEFINE_FREE`, `DEFINE_REALLOC`, and similar macros. It can provide the allocator symbols used by standard wrappers like `realloc.c`, `valloc.c`, and allocator internals.

## Risks
Chunk metadata and negative padding offsets are delicate; corrupt pointers, double frees, or alignment mistakes can damage the free list. The allocator is simple first-fit and can fragment. Overflow checks exist for key paths but depend on `malloc_size_t` and `MAX_ALLOC_SIZE` assumptions.

## Test/Build Signals
Build signals include one definition per selected allocator symbol and correct macro mapping for `_LIBC`. Runtime tests should cover allocation/free coalescing, realloc shrink/grow, calloc overflow, memalign power-of-two rejection, page alignment, double-free detection, and mallinfo accounting.
