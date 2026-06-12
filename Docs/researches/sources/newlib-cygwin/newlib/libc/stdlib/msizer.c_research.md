# Research: sources/newlib-cygwin/newlib/libc/stdlib/msizer.c

## Purpose

`msizer.c` selects the reentrant malloc usable-size query from the shared allocator source.

## Important APIs/Data Structures

- The generated API is `_malloc_usable_size_r(struct _reent *ptr, void *aptr)` selected by `DEFINE_MALLOC_USABLE_SIZE`.

## Control Flow

The selector defines `DEFINE_MALLOC_USABLE_SIZE` and includes `_mallocr.c`; the included source inspects allocator chunk metadata.

## Dependencies

`_mallocr.c` supplies the actual metadata layout and query implementation.

## Integration Points

The public `malloc_usable_size()` wrapper delegates to the function emitted by this file.

## Risks

- The query must stay consistent with chunk layout and alignment rules in the allocator core.
- Selector macro drift can emit the wrong function or duplicate symbols.

## Test/Build Signals

Build should emit the usable-size reentrant symbol once. Runtime tests should compare requested and usable sizes across allocation classes and verify no allocator state mutation.
