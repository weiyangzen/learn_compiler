# Research: sources/newlib-cygwin/newlib/libc/stdlib/malignr.c

## Purpose

`malignr.c` selects the `_memalign_r` implementation from the shared malloc source by defining `DEFINE_MEMALIGN` before including the allocator body.

## Important APIs/Data Structures

- The generated API is `_memalign_r(struct _reent *ptr, size_t align, size_t bytes)` from the shared malloc implementation.

## Control Flow

This file has preprocessor control flow only: define the feature macro, include `_mallocr.c`, and let that shared source emit just the reentrant aligned-allocation function.

## Dependencies

`_mallocr.c` is the shared allocator implementation selected by the macro. Public declarations come from the allocator headers included by that file.

## Integration Points

The public `memalign()` wrapper in `malign.c` delegates to the function emitted by this file. Keeping a tiny selector file lets newlib build allocator entry points as separate objects.

## Risks

- The selector depends entirely on `_mallocr.c` honoring `DEFINE_MEMALIGN` without emitting conflicting functions.
- Debugging the compiled function requires following the include-generated source rather than this three-line file.

## Test/Build Signals

Build should produce exactly the reentrant memalign object without duplicate allocator symbols. Runtime validation comes through `memalign()` and direct `_memalign_r` alignment tests.
