# Research: sources/newlib-cygwin/newlib/libc/machine/nvptx/mallocr.c

## Purpose

`mallocr.c` provides NVPTX reentrant allocation wrappers for newlib internals.

## Important APIs and Data Structures

The APIs are `_malloc_r(struct _reent *, size_t)` and `_free_r(struct _reent *, void *)`. Both ignore the reentrancy pointer and delegate to `malloc`/`free`.

## Control Flow

Each wrapper is straight-line: `_malloc_r` returns `malloc(n)` and `_free_r` calls `free(p)`.

## Dependencies

It depends on `<stdlib.h>` and the local NVPTX non-reentrant allocation functions.

## Integration Points

These symbols satisfy newlib's reentrant allocation interface while using the simplified device allocator backend.

## Risks

Ignoring reentrancy state can be acceptable for this target but limits future allocator diagnostics or per-thread errno behavior.

## Test and Build Signals

Build signals are `_malloc_r` and `_free_r` symbols in NVPTX libc. Runtime signals are behavior identical to direct `malloc` and `free` calls.
