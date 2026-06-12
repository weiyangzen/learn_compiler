# Research: sources/newlib-cygwin/newlib/libc/machine/nvptx/realloc.c

## Purpose

`realloc.c` implements NVPTX `realloc` using local `malloc`, stored allocation sizes, `__builtin_memcpy`, and `free`.

## Important APIs and Data Structures

The exported API is `void *realloc(void *, size_t)`. It reads the old allocation size from the header slot stored immediately before the user pointer by `malloc.c`.

## Control Flow

The function allocates a new block of `new_size`. If both old and new pointers are non-null, it copies the smaller of old and new sizes, frees the old block, and returns the new pointer. If allocation fails, it returns null without freeing the old block.

## Dependencies

It depends on `<stdlib.h>`, the NVPTX malloc header layout, `__builtin_memcpy`, and `free`.

## Integration Points

This completes the NVPTX heap wrapper set and is paired with `_realloc_r` in `reallocr.c`.

## Risks

The implementation does not special-case `old_ptr == NULL` beyond returning a fresh allocation, but `realloc(ptr, 0)` behavior depends on `malloc(0)`. Header corruption causes copy-size corruption.

## Test and Build Signals

Build signals are consistent header arithmetic with `malloc.c` and `free.c`. Runtime tests should cover grow, shrink, null old pointer, allocation failure, and zero-size behavior.
