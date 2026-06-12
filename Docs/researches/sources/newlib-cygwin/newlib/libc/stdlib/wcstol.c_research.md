# Research: sources/newlib-cygwin/newlib/libc/stdlib/wcstol.c

## Purpose
Implements wide-character conversion to `long` through `wcstol`, `wcstol_l`, and `_wcstol_r`.

## Important APIs/Data Structures
Internal `_wcstol_l` uses `wchar_t` input scanning, unsigned long accumulation, `LONG_MIN`/`LONG_MAX` cutoffs, and `wchar_t **endptr`.

## Control Flow
The parser skips wide locale whitespace, consumes optional sign, handles `0x` for base 0 or 16, defaults base, scans ASCII wide digits/letters, detects overflow, clamps and sets `ERANGE`, applies sign, and sets `endptr`.

## Dependencies
Includes `<limits.h>`, `<wctype.h>`, `<errno.h>`, `<wchar.h>`, `<reent.h>`, and locale support.

## Integration Points
Wide counterpart of `strtol.c`. Public wrappers use current locale and `_REENT`.

## Risks
No explicit invalid-base check before cutoff division. Digit handling is ASCII-only despite locale-aware whitespace.

## Test/Build Signals
Tests should include wide whitespace, signs, base autodetection, overflow/underflow, invalid/no digits, and `endptr` behavior.
