# Research: sources/newlib-cygwin/newlib/libc/stdlib/malloc.c

## Purpose

`malloc.c` provides public non-reentrant wrappers and user-facing documentation for the core heap allocation API.

## Important APIs/Data Structures

- `malloc(size_t nbytes)` delegates to `_malloc_r(_REENT, nbytes)`.
- `free(void *aptr)` delegates to `_free_r(_REENT, aptr)`.
- The documentation block also describes `realloc`, `reallocf`, `memalign`, and `malloc_usable_size` families implemented in sibling files.

## Control Flow

When `MALLOC_PROVIDED` is defined, this file emits only a dummy symbol so an external allocator can replace newlib's implementation. Otherwise, and when `_REENT_ONLY` is not defined, the wrappers forward to reentrant allocator functions.

## Dependencies

`_ansi.h`, `reent.h`, `stdlib.h`, and `malloc.h` provide declarations. The actual heap behavior lives in the `_malloc_r` and `_free_r` implementations selected from the shared allocator source.

## Integration Points

These are the standard libc entry points most application code uses. They integrate with platform hooks such as `_sbrk_r`, `__malloc_lock`, and `__malloc_unlock` through the reentrant allocator core.

## Risks

- Wrapper behavior is simple, but allocator correctness depends on the reentrant core and platform heap hooks.
- Build configuration determines whether these symbols exist or are replaced externally.
- The public API returns live heap pointers whose misuse cannot be detected by this wrapper layer.

## Test/Build Signals

Build signals include `MALLOC_PROVIDED` and `_REENT_ONLY` variants. Runtime tests should allocate, free, allocate zero bytes, exhaust memory, and exercise locking through concurrent public API calls.
