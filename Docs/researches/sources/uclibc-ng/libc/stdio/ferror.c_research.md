# Research: sources/uclibc-ng/libc/stdio/ferror.c

## Purpose
Implements locked or unlocked error status queries.

## Important APIs/Data Structures
With `__DO_UNLOCKED`, defines `ferror_unlocked`; with threads, defines locked `ferror`. Both return `__FERROR_UNLOCKED(stream)`.

## Control Flow
The locked form takes the auto stream lock; the unlocked form directly validates and reads the flag.

## Dependencies
Depends on `_stdio.h` and selector macros.

## Integration Points
Pairs with `ferror_unlocked.c and observes errors set by _READ.c`, `_WRITE.c`, and transition helpers.

## Risks
Must preserve exact flag semantics; symbol/alias behavior varies with thread support.

## Test/Build Signals
Tests should force read/write errors, query locked/unlocked status, and verify `clearerr` clears it.
