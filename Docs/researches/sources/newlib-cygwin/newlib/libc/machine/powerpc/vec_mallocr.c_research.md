# Research: sources/newlib-cygwin/newlib/libc/machine/powerpc/vec_mallocr.c

## Purpose
Contains the shared implementation blocks for reentrant vector calloc and realloc with 16-byte malloc alignment.

## Important APIs/Data Structures
Defines allocator metadata helpers copied from Doug Lea malloc: `struct malloc_chunk`, `mchunkptr`, chunk-size/alignment macros, `MALLOC_ZERO`, and `MALLOC_COPY`. Macro names map to `_vec_calloc_r`, `_vec_realloc_r`, `_memalign_r`, and `_free_r`.

## Control Flow
When `DEFINE_VECREALLOC` is set, `_vec_realloc_r` handles NULL as aligned allocation, grows by allocating/copying/freeing, and shrinks by splitting chunks. When `DEFINE_VECCALLOC` is set, `_vec_calloc_r` allocates with `_memalign_r(16, size)` and zeroes the block.

## Dependencies
Includes `sys/config.h`, `reent.h`, `string.h`, and `malloc.h`; uses `__malloc_lock`, `__malloc_unlock`, `_memalign_r`, and `_free_r`.

## Integration Points
Included by `vec_callocr.c` and `vec_reallocr.c` to instantiate selected symbols. It must track newlib malloc chunk layout because it directly inspects headers.

## Risks
High risk comes from depending on internal malloc metadata, shrink splitting correctness, lock/unlock pairing, and multiplication overflow in calloc size calculation.

## Test/Build Signals
Build each macro-instantiated translation unit. Tests should cover aligned results, realloc grow/shrink, data preservation, zeroing, malloc-lock instrumentation, and heap consistency after split/free.
