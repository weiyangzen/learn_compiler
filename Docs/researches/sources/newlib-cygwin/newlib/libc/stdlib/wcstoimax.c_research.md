# Research: sources/newlib-cygwin/newlib/libc/stdlib/wcstoimax.c

## Purpose
Implements wide-character conversion to `intmax_t` with locale and reentrant variants.

## Important APIs/Data Structures
Exports `_wcstoimax_r`, `wcstoimax_l`, and `wcstoimax`. Internal `_wcstoimax_l` accumulates in `uintmax_t` and checks against `INTMAX_MIN`/`INTMAX_MAX`.

## Control Flow
The function skips wide locale whitespace, consumes sign and hex prefix, defaults base, rejects bases outside 2..36 with `EINVAL`, scans ASCII wide digits/letters, detects overflow with cutoff/cutlim, applies sign, sets `endptr`, and returns the clamped or accumulated result.

## Dependencies
Uses `<wchar.h>`, `<wctype.h>`, `<inttypes.h>`, `<stdint.h>`, `<errno.h>`, `<reent.h>`, and locale support.

## Integration Points
Wide analogue of `strtoimax.c`, sharing the same conversion rules but operating on `wchar_t` input.

## Risks
Only ASCII digit letters are active; locale digit conversion is behind a disabled `notyet` block. One lowercase branch compares against plain `'a'`/`'z'` constants while subtracting `L'a'`.

## Test/Build Signals
Tests should cover wide whitespace, base prefixes, invalid bases, no conversion, min/max boundaries, overflow, and `endptr`.
