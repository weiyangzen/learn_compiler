# Research: sources/newlib-cygwin/newlib/libc/machine/powerpc/vec_malloc.c

## Purpose
Defines the public AltiVec allocation wrapper that returns 16-byte-aligned storage.

## Important APIs/Data Structures
Exports `vec_malloc` when `_REENT_ONLY` is not set. The reentrant implementation is `_memalign_r(_REENT, 16, nbytes)` rather than a local allocator.

## Control Flow
The wrapper directly delegates to `_memalign_r` and returns its result.

## Dependencies
Includes `_ansi.h`, `reent.h`, `stdlib.h`, and `malloc.h`.

## Integration Points
Public API companion to `_vec_malloc_r`, `vec_realloc`, `vec_free`, and `vec_calloc` for vector-safe heap memory.

## Risks
Risk is mostly ABI expectation: callers must free through compatible heap APIs and expect 16-byte alignment.

## Test/Build Signals
Build with non-`_REENT_ONLY`; test returned alignment, zero-size behavior, and free/realloc compatibility.
