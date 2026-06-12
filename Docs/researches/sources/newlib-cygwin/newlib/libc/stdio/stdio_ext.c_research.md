# Research: sources/newlib-cygwin/newlib/libc/stdio/stdio_ext.c

## Purpose
Implements GNU/Solaris-style stdio inspection helpers for buffer and mode state.

## Important APIs/Data Structures
Exports `__fbufsize`, `__fpending`, `__flbf`, `__freadable`, `__fwritable`, `__freading`, and `__fwriting`; reads private `FILE` fields and flags.

## Control Flow
Each function computes a small property from the stream: buffer size, pending output bytes, line-buffer flag, readability/writability, or current read/write mode.

## Dependencies
Depends on `stdio.h` and newlib private flag layout exposed through headers.

## Integration Points
Diagnostic/introspection extension layer for applications or tests that need to observe stdio internals without mutating them.

## Risks
These APIs expose private implementation details; flag layout changes can silently change results. Wide streams and uninitialized streams may have surprising pending counts.

## Test/Build Signals
Tests should query streams in unbuffered, line-buffered, read, write, and pending-output states.
