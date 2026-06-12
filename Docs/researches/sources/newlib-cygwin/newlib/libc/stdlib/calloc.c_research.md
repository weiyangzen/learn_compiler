# Research: sources/newlib-cygwin/newlib/libc/stdlib/calloc.c

## Purpose
`calloc.c` exposes the public non-reentrant `calloc` API when malloc is not externally provided.

## Important APIs/Data Structures
`calloc(size_t n, size_t size)` returns `_calloc_r(_REENT, n, size)` outside `_REENT_ONLY`. Under `MALLOC_PROVIDED`, the file emits only a dummy symbol.

## Control Flow
The public wrapper directly delegates to the reentrant allocator. The real multiplication overflow check, allocation, and zeroing live in `_mallocr.c` when compiled with `DEFINE_CALLOC`.

## Dependencies
It depends on `string.h`, `stdlib.h`, `_REENT`, `_calloc_r`, `MALLOC_PROVIDED`, and `_REENT_ONLY` configuration.

## Integration Points
This file connects the standard `calloc` name to newlib's reentrant allocation implementation, while allowing targets to provide their own malloc family.

## Risks
All allocator semantics are inherited from `_calloc_r`. Builds with `MALLOC_PROVIDED` intentionally do not define the real function here.

## Test/Build Signals
Build signals are correct symbol presence for malloc-provided versus newlib-malloc configurations. Runtime tests should verify zero-filled memory and overflow failure through `_calloc_r`.
