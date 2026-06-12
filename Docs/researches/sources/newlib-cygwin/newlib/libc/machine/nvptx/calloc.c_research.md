# Research: sources/newlib-cygwin/newlib/libc/machine/nvptx/calloc.c

## Purpose

`calloc.c` implements NVPTX `calloc` by composing the local `malloc` wrapper and `memset`.

## Important APIs and Data Structures

The exported API is `void *calloc(size_t size, size_t len)`. It allocates `size * len` bytes and zeros the allocation.

## Control Flow

The function calls `malloc(size * len)`, returns null on allocation failure, and otherwise calls `memset(p, 0, size * len)` and returns that pointer.

## Dependencies

It depends on `<stdlib.h>`, `<string.h>`, the NVPTX `malloc` wrapper, and `memset`.

## Integration Points

This is part of the NVPTX allocation layer selected by `Makefile.inc`, with reentrant `_calloc_r` delegating to it.

## Risks

The multiplication is unchecked, so `size * len` overflow can allocate too little and then zero too little relative to caller intent. There is no errno handling.

## Test and Build Signals

Build signals are `calloc` linked with malloc/free wrappers. Runtime tests should cover zeroing, null returns, zero-sized requests, and large multiplication overflow behavior.
