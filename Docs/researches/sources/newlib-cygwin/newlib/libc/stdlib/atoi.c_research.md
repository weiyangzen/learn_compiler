# Research: sources/newlib-cygwin/newlib/libc/stdlib/atoi.c

## Purpose
`atoi.c` implements decimal string-to-int conversion and the reentrant `_atoi_r` variant.

## Important APIs/Data Structures
`atoi(const char *s)` is emitted outside `_REENT_ONLY` and returns `(int) strtol(s, NULL, 10)`. `_atoi_r(struct _reent *, const char *)` returns `(int) _strtol_r(ptr, s, NULL, 10)`.

## Control Flow
Both functions delegate all parsing to the long integer conversion routines using base 10 and no end pointer, then cast to `int`.

## Dependencies
It depends on `stdlib.h`, `_ansi.h`, `strtol`, `_strtol_r`, `_REENT_ONLY`, and `struct _reent`.

## Integration Points
It provides the historical simple integer conversion API while sharing parser behavior with `strtol` and newlib reentrancy.

## Risks
The cast from `long` to `int` can truncate out-of-range values. No end pointer is exposed, and local code does not set or clear `errno`.

## Test/Build Signals
Tests should compare to `strtol` for whitespace, signs, invalid input, overflow through cast behavior, and `_REENT_ONLY` symbol gating.
