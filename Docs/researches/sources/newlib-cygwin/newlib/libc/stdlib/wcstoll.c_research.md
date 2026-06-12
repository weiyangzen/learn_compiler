# Research: sources/newlib-cygwin/newlib/libc/stdlib/wcstoll.c

## Purpose
Implements wide-character conversion to `long long`.

## Important APIs/Data Structures
Exports `_wcstoll_l`, `_wcstoll_r`, `wcstoll_l`, and `wcstoll`. Uses `unsigned long long` accumulation with `LONG_LONG_MIN`/`LONG_LONG_MAX` cutoffs.

## Control Flow
The parser skips wide locale whitespace, consumes sign, recognizes optional hex prefix, defaults base, scans wide ASCII digits/letters, detects overflow through cutoff/cutlim, clamps and sets `ERANGE`, applies sign, and positions `endptr`.

## Dependencies
Includes `<limits.h>`, `<wctype.h>`, `<errno.h>`, `<wchar.h>`, `<reent.h>`, and locale support.

## Integration Points
Wide analogue of `strtoll.c`. `wcstoll_r.c` is a placeholder, so this file owns the actual reentrant symbol.

## Risks
Invalid base is not explicitly rejected before cutoff division. Locale affects whitespace, not digit values.

## Test/Build Signals
Tests should cover long-long boundaries, overflow/underflow, base handling, wide whitespace, no conversion, and `endptr`.
