# Research: sources/newlib-cygwin/newlib/libc/stdio/putchar.c

## Purpose
Implements locked single-byte output to stdout.

## Important APIs/Data Structures
`_putchar_r` and `putchar`; delegates to `_putc_r` on `_stdout_r`.

## Control Flow
Initializes stdout as needed, then writes the character to the current reentrant stdout stream through the locked putc path.

## Dependencies
Depends on `_REENT_SMALL_CHECK_INIT`, `_stdout_r`, and `_putc_r`.

## Integration Points
Public stdout character API built on the stream-specific putc implementation.

## Risks
Stdout initialization and reentrant stream selection must be correct, especially for per-thread reent structures.

## Test/Build Signals
Tests should cover stdout output, EOF on write failure, and reentrant wrapper behavior.

Additional research note: This file also verifies the layering rule used throughout stdio: public convenience APIs should be thin over stream-specific primitives rather than reopening buffering logic. The important observable behavior is inherited from `_putc_r`, including locking, stdout error flag updates, and byte return values.
