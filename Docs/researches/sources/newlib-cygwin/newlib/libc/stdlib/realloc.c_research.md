# Research: sources/newlib-cygwin/newlib/libc/stdlib/realloc.c

## Purpose
Provides the public `realloc` wrapper around Newlib's reentrant allocator.

## Important APIs/Data Structures
Exports `realloc(void *, size_t)` unless `_REENT_ONLY` or `MALLOC_PROVIDED`. If `MALLOC_PROVIDED` is set, only `_dummy_realloc` is defined.

## Control Flow
The wrapper simply calls `_realloc_r(_REENT, ap, nbytes)` and returns the result.

## Dependencies
Uses `<_ansi.h>`, `<reent.h>`, `<stdlib.h>`, and `<malloc.h>`. Behavior comes from the active allocator implementation.

## Integration Points
Connects standard libc allocation calls to `_realloc_r`, which may come from `_mallocr.c`, `nano-mallocr.c`, or a target-provided allocator.

## Risks
All pointer validity, zero-size semantics, and allocation failure behavior are delegated. `MALLOC_PROVIDED` changes symbol ownership and must match the platform allocator setup.

## Test/Build Signals
Build tests should cover both normal and `MALLOC_PROVIDED` configurations. Runtime tests belong with allocator conformance: grow, shrink, null pointer, zero size, and failure preserving the old allocation.
