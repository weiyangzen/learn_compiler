# Research: sources/newlib-cygwin/newlib/libc/stdio/putchar_u.c

## Purpose
Implements unlocked single-byte output to stdout.

## Important APIs/Data Structures
`_putchar_unlocked_r` and `putchar_unlocked`; delegates to `putc_unlocked`.

## Control Flow
Initializes or locates stdout and writes one byte without acquiring the stream lock.

## Dependencies
Depends on `_stdout_r` and unlocked putc support.

## Integration Points
Performance-oriented stdout character API for explicitly locked or single-threaded contexts.

## Risks
Concurrent use without external locking can corrupt stdout buffer state.

## Test/Build Signals
Runtime signals include parity with `putchar` in single-threaded contexts and correct behavior inside `flockfile` regions.

Additional research note: Although small, the file is part of the stdout fast path: it selects the reentrant stdout stream and then relies on `putc_unlocked` to consume the byte through normal buffer macros. Tests should include a caller-held `flockfile(stdout)` case, because that is the intended safe multi-threaded use of the unlocked API.
