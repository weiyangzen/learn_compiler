# Research: sources/uclibc-ng/libc/stdio/feof.c

## Purpose
Implements locked or unlocked EOF status queries.

## Important APIs/Data Structures
With `__DO_UNLOCKED`, defines `feof_unlocked`; with threads, defines locked `feof`. Both return `__FEOF_UNLOCKED(stream)` after validation.

## Control Flow
Unlocked path validates and returns the EOF flag; locked path surrounds it with automatic stream locking.

## Dependencies
Depends on `_stdio.h` and selector macros.

## Integration Points
Pairs with `feof_unlocked.c` and integrates with all read paths that set `__FLAG_EOF`.

## Risks
EOF status must not be confused with errors; symbol generation differs in thread and no-thread builds.

## Test/Build Signals
Tests should read to EOF, query before/after `clearerr`, and verify locked/unlocked availability.
