# Research: sources/newlib-cygwin/newlib/libc/stdlib/strtol.c

## Purpose
Implements `strtol`, `strtol_l`, and `_strtol_r` for conversion to `long`.

## Important APIs/Data Structures
Internal `_strtol_l` uses unsigned accumulation, `LONG_MIN`/`LONG_MAX`, `cutoff`, `cutlim`, and an `any` state that records no digits, digits, or overflow.

## Control Flow
The parser skips locale whitespace, reads an optional sign, handles optional `0x` for base 0 or 16, defaults base 0 to octal or decimal, then accumulates digits in bases up to 36 with overflow checks. It clamps on overflow, sets reentrant `errno`, and positions `endptr`.

## Dependencies
Includes `<limits.h>`, `<ctype.h>`, `<errno.h>`, `<stdlib.h>`, `<reent.h>`, and locale support.

## Integration Points
Public wrappers call `_strtol_l` with `_REENT` and current locale. This file is a template counterpart to `strtoll.c` and wide `wcstol.c`.

## Risks
The base validation path sets global `errno` rather than `_REENT_ERRNO` for invalid base. Digit handling is ASCII-only.

## Test/Build Signals
Tests should include base 0 prefixes, base 16 prefix with no following hex digit, overflow, underflow, invalid base, no digits, and locale whitespace.
