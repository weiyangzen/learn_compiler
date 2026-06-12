# Research: sources/newlib-cygwin/newlib/libc/stdlib/mallocr.c

## Purpose

`mallocr.c` selects the reentrant malloc implementation from the shared allocator source.

## Important APIs/Data Structures

- The generated API is `_malloc_r(struct _reent *ptr, size_t bytes)` from `_mallocr.c`.

## Control Flow

The file defines `DEFINE_MALLOC` and includes `_mallocr.c`; the included source emits the allocation routine and its internal control flow.

## Dependencies

`_mallocr.c` supplies chunk management, free-list/bin logic, heap extension, and locking integration.

## Integration Points

The public `malloc()` wrapper delegates to the function emitted by this selector. Separate selector objects let the build include only requested allocator entry points.

## Risks

- The selector must stay synchronized with macro names expected by `_mallocr.c`.
- Allocator behavior cannot be understood from this file alone; reviewers must inspect the shared source selected by the macro.

## Test/Build Signals

Build should emit one `_malloc_r` definition and no unrelated allocator entry points from this object. Runtime validation is through standard allocation, alignment, free, and exhaustion tests.
