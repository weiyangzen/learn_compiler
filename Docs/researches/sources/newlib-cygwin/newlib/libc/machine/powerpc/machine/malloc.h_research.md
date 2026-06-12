# Research: sources/newlib-cygwin/newlib/libc/machine/powerpc/machine/malloc.h

## Purpose

`machine/malloc.h` declares PowerPC AltiVec vector allocation functions for malloc-related headers.

## Important APIs and Data Structures

When `__ALTIVEC__` is defined, it declares `vec_calloc`, `_vec_calloc_r`, `vec_free`, `vec_malloc`, `vec_realloc`, and `_vec_realloc_r`, and maps `_vec_freer` to `_freer` and `_vec_mallocr` to `_memalign_r`.

## Control Flow

The header has no runtime flow; declarations are conditionally exposed by the preprocessor.

## Dependencies

It depends on `__ALTIVEC__`, `size_t`, `struct _reent`, and generic newlib allocation symbols such as `_freer` and `_memalign_r` being declared in the including context.

## Integration Points

This machine header lets PowerPC AltiVec users access vector-aligned allocation APIs through malloc-related includes.

## Risks

Header/source conditionals must match `Makefile.inc`; otherwise declarations may appear without definitions. Macro aliases also mean ABI changes in generic allocator names affect vector APIs.

## Test and Build Signals

Build signals are declarations visible only in AltiVec builds and matching vector allocation objects linked by the machine build.
