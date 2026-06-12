# Research: sources/newlib-cygwin/newlib/libc/stdio/setbuffer.c

## Purpose
Implements BSD `setbuffer` in terms of `setvbuf` with caller-provided size.

## Important APIs/Data Structures
`setbuffer`; maps non-null buffers to `_IOFBF` and null buffers to `_IONBF`.

## Control Flow
The wrapper forwards the buffer and size to `setvbuf`; null buffers request unbuffered mode.

## Dependencies
Depends on `setvbuf` and BSD extension availability.

## Integration Points
Provides a compatibility entry point over the main buffering implementation.

## Risks
No direct error result is exposed, and invalid timing after I/O inherits setvbuf constraints.

## Test/Build Signals
Tests should cover custom buffer sizes, null buffer unbuffered mode, and behavior before/after stream use.

Additional research note: Unlike `setbuf`, this BSD extension preserves the caller-provided length, so it is the compatibility path for non-`BUFSIZ` external buffers. The main correctness signal is that newlib must mark the buffer as caller-owned so close or later reconfiguration does not free it.
