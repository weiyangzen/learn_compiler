# Research: sources/uclibc-ng/libc/stdio/__freading.c

## Purpose
Reports whether a stream is read-only or currently reading.

## Important APIs/Data Structures
`__freading(FILE *stream)` returns `__STDIO_STREAM_IS_READING_OR_READONLY(stream)`.

## Control Flow
Control flow is validation followed by a single `_stdio.h` macro query with no locking or state mutation.

## Dependencies
Depends on `_stdio.h` and `<stdio_ext.h>`.

## Integration Points
Provides Solaris/GNU `stdio_ext` introspection over uClibc private `FILE` flags.

## Risks
These functions expose internal state assumptions; callers may observe transient state if they call without external locking.

## Test/Build Signals
Tests should create streams in read/write/update modes, alter buffering, perform I/O transitions, and compare reported state.
