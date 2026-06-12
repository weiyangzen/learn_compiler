# Research: sources/newlib-cygwin/newlib/libc/machine/powerpc/vec_free.c

## Purpose
Defines the public AltiVec free wrapper.

## Important APIs/Data Structures
Exports `vec_free` when `_REENT_ONLY` is not set and calls `_free_r(_REENT, aptr)`.

## Control Flow
Single-step delegation to the reentrant heap free routine.

## Dependencies
Includes `_ansi.h`, `reent.h`, and `stdlib.h`.

## Integration Points
Completes the public vector allocation API; compatible with memory from `vec_malloc`, `vec_calloc`, and `vec_realloc` because those use the same heap family.

## Risks
Risk is misuse with non-heap or differently aligned pointers, inherited from normal free semantics.

## Test/Build Signals
Build with public wrappers enabled; test freeing NULL and memory allocated by vector allocation routines.
