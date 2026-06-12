# Research: sources/newlib-cygwin/newlib/libc/stdlib/aligned_alloc.c

## Purpose
`aligned_alloc.c` implements the C11 aligned allocation API as a thin wrapper around newlib's reentrant memalign allocator.

## Important APIs/Data Structures
`aligned_alloc(size_t align, size_t size)` returns `_memalign_r(_REENT, align, size)`.

## Control Flow
The function does no local validation; it forwards the current reentrancy object, alignment, and size to `_memalign_r` and returns the result.

## Dependencies
It depends on `reent.h`, `stdlib.h`, `malloc.h`, `_REENT`, and `_memalign_r`.

## Integration Points
It exposes the standard C11 name while reusing the allocator implementation compiled from `_mallocr.c` or the configured malloc variant.

## Risks
C11 requires size to be a multiple of alignment, but this wrapper does not enforce that contract locally. Any alignment validation, `errno`, and fragmentation behavior are inherited from `_memalign_r`.

## Test/Build Signals
Tests should cover valid aligned allocations, invalid alignment/size combinations as implemented by `_memalign_r`, and that returned pointers can be freed by the normal free path.
