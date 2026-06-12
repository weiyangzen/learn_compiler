# Research: sources/uclibc-ng/libc/stdio/__fpurge.c

## Purpose
Implements `__fpurge`, discarding all buffered input/output and ungot state for a stream.

## Important APIs/Data Structures
`__fpurge(FILE *stream)` resets getc/putc macro pointers, read buffer positions, ungot bytes, mbstate, wide ungot widths, and reading/writing mode flags.

## Control Flow
The function validates, clears buffer and orientation-adjacent transient state, masks out reading/writing flags, then validates again.

## Dependencies
Depends on `_stdio.h` and `<stdio_ext.h>`.

## Integration Points
Used by GNU/Solaris-compatible callers that need to drop pending stdio data without closing the stream.

## Risks
Discarding buffered output can lose data by design; state reset must stay consistent for subsequent read/write transitions.

## Test/Build Signals
Tests should purge reading streams with buffered data, writing streams with pending output, wide streams, and streams with ungot characters.
