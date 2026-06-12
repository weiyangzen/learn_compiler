# Research: sources/newlib-cygwin/newlib/libc/stdlib/malign.c

## Purpose

`malign.c` provides the public `memalign()` wrapper for aligned allocation when full malloc support is compiled in.

## Important APIs/Data Structures

- `memalign(size_t align, size_t nbytes)` returns an allocation aligned to `align`.

## Control Flow

The wrapper forwards directly to `_memalign_r(_REENT, align, nbytes)` when `_REENT_ONLY` is not defined and malloc is not provided externally.

## Dependencies

`_ansi.h`, `reent.h`, `stdlib.h`, and `malloc.h` provide declarations and the reentrant allocator API.

## Integration Points

This is the non-reentrant public entry point for the allocator implemented by the reentrant malloc core. It shares locking, heap expansion, and error behavior with `_memalign_r`.

## Risks

- Alignment validity and power-of-two checks are enforced by the underlying allocator, not this wrapper.
- The file is excluded when `MALLOC_PROVIDED` or `_REENT_ONLY` changes the allocator surface.

## Test/Build Signals

Tests should cover valid alignments, invalid alignments, zero-size requests, returned-pointer alignment, and builds with external malloc or reentrant-only settings.
