# Research: sources/newlib-cygwin/newlib/libc/stdio/rget.c

## Purpose
Provides the slow path for `getc` when the input buffer is empty.

## Important APIs/Data Structures
`__srget_r` and `__srget`; uses `__srefill_r` and stream buffer fields.

## Control Flow
The function refills the stream, returns `EOF` if refill fails, otherwise decrements the read count and returns the next byte from the buffer.

## Dependencies
Depends on `__srefill_r`, errno/EOF handling, and `FILE` read buffer state.

## Integration Points
Used by getc-style macros/functions when the fast inline path cannot consume a buffered byte.

## Risks
Must update `_r` and `_p` exactly once after refill; off-by-one errors corrupt subsequent reads.

## Test/Build Signals
Runtime signals include buffered reads, EOF, read errors, and ungetc/refill interactions.

Additional research note: This is the classic stdio macro miss path: fast getc consumes buffered bytes inline, and this function handles the expensive refill only when needed. That split makes boundary tests important at exactly the last buffered byte and the first byte after a refill.
