# Research: sources/newlib-cygwin/newlib/libc/stdlib/atol.c

## Purpose
`atol.c` implements decimal string-to-long conversion and the reentrant `_atol_r` variant.

## Important APIs/Data Structures
`atol(const char *s)` returns `strtol(s, NULL, 10)` outside `_REENT_ONLY`; `_atol_r(struct _reent *, const char *)` returns `_strtol_r(ptr, s, NULL, 10)`.

## Control Flow
Both wrappers delegate parsing to base-10 `strtol` implementations and discard end-pointer information.

## Dependencies
It depends on `stdlib.h`, `_ansi.h`, `strtol`, `_strtol_r`, `_REENT_ONLY`, and `struct _reent`.

## Integration Points
It is the long-valued companion to `atoi` and follows newlib's reentrant wrapper pattern.

## Risks
Invalid input and range behavior are inherited from `strtol`, but callers receive no end pointer. `_REENT_ONLY` changes exported symbols.

## Test/Build Signals
Tests should compare `atol` and `_atol_r` to `strtol`/`_strtol_r` for signs, whitespace, invalid strings, and range errors.
