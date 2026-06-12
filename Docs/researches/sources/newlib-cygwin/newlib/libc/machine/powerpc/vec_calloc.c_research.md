# Research: sources/newlib-cygwin/newlib/libc/machine/powerpc/vec_calloc.c

## Purpose
Defines the public zero-initializing AltiVec allocation wrapper.

## Important APIs/Data Structures
Exports `vec_calloc` when `_REENT_ONLY` is not set and delegates to `_vec_calloc_r(_REENT, n, size)`.

## Control Flow
No local allocation logic; it passes count and element size to the reentrant implementation.

## Dependencies
Includes `string.h` and `stdlib.h`.

## Integration Points
Pairs with `vec_malloc` and the `_vec_calloc_r` implementation generated from `vec_mallocr.c`.

## Risks
Risk lies in size multiplication and zeroing behavior inside the delegated implementation, not this wrapper.

## Test/Build Signals
Build with public wrappers enabled; test zero-fill, 16-byte alignment, and failure propagation.
