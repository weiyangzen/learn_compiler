# Research: sources/newlib-cygwin/newlib/libc/machine/nvptx/reallocr.c

## Purpose

`reallocr.c` provides the reentrant newlib `_realloc_r` wrapper for NVPTX.

## Important APIs and Data Structures

The exported API is `_realloc_r(struct _reent *, void *, size_t) _NOTHROW`. It ignores the reentrancy pointer and delegates to `realloc`.

## Control Flow

The function returns `realloc(p, n)` directly.

## Dependencies

It depends on `<stdlib.h>`, `_NOTHROW`, and the local NVPTX `realloc` implementation.

## Integration Points

Newlib internals can call `_realloc_r` while the target still uses the simplified non-reentrant device allocator.

## Risks

Ignoring reentrancy state limits error reporting and allocator customization. The `_NOTHROW` declaration must match the surrounding newlib headers.

## Test and Build Signals

Build signals are a `_realloc_r` symbol with no exception/throw mismatch. Runtime tests should match direct `realloc` behavior.
