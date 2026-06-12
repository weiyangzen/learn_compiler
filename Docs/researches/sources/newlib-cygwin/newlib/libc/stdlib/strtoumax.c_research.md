# Research: sources/newlib-cygwin/newlib/libc/stdlib/strtoumax.c

## Purpose
Implements `strtoumax` and locale/reentrant variants for conversion to `uintmax_t`.

## Important APIs/Data Structures
Exports `_strtoumax_r`, `strtoumax_l`, and `strtoumax`. Internal `_strtoumax_l` uses `uintmax_t`, `UINTMAX_MAX`, and cutoff/cutlim overflow detection.

## Control Flow
The parser skips locale whitespace, consumes optional sign and hex prefix, defaults base when zero, rejects bases outside 2..36 by setting `EINVAL`, accumulates valid ASCII digits, detects overflow, applies unsigned negation, and sets `endptr`.

## Dependencies
Uses `<ctype.h>`, `<errno.h>`, `<inttypes.h>`, `<stdint.h>`, `<reent.h>`, and locale support.

## Integration Points
Maximum-width counterpart to `strtoul` and `strtoull`. Public wrappers use current locale and `_REENT`.

## Risks
Locale affects whitespace only, not digit values. Negative inputs are accepted by wrapping in unsigned type.

## Test/Build Signals
Tests should cover `UINTMAX_MAX`, overflow, invalid bases, no conversion, negative values, prefix handling, and locale whitespace.
