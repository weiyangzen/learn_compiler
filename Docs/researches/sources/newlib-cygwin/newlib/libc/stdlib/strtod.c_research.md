# Research: sources/newlib-cygwin/newlib/libc/stdlib/strtod.c

## Purpose
Implements `strtod`, `strtof`, locale variants, and `_strtod_r` using David Gay's dtoa/gdtoa conversion logic to parse decimal, hexadecimal, infinity, and NaN floating literals.

## Important APIs/Data Structures
Exports `_strtod_l`, `_strtod_r`, `strtod_l`, `strtod`, `strtof_l`, and `strtof`. Uses dtoa types/macros from `mprec.h` and `gdtoa.h`, including `Bigint`, `FPI`, `U`, exponent masks, and endian word access macros.

## Control Flow
The parser skips whitespace/sign, handles special infinity/NaN paths, reads decimal or hexadecimal significant digits, scales by powers of ten or two, then iteratively compares big-integer representations to round to the nearest representable double. `strtof` calls `_strtod_l`, casts to float, preserves NaN sign where handled, and sets `ERANGE` for overflow or float-only underflow cases.

## Dependencies
Depends on `<errno.h>`, `<stdlib.h>`, `<string.h>`, `mprec.h`, `gdtoa.h`, locale data from `../locale/setlocale.h`, and build macros controlling IEEE arithmetic, floating rounding, hex floats, and errno behavior.

## Integration Points
`wcstod.c` converts wide strings to multibyte and delegates here. `strtold.c` may fall back to `_strtod_l` when `long double` equals `double` or unsupported formats are configured.

## Risks
This is a precision-critical parser with many architecture guards. Locale decimal points, underflow scaling, NaN payload parsing, and `strtof` double-rounding are key risk areas.

## Test/Build Signals
Tests should include decimal halfway cases, hex floats, infinities, NaNs, locale decimal points, overflow/underflow errno, `endptr` positioning, and 32-bit-double builds. Build signals depend on `IEEE_Arith`, `_DOUBLE_IS_32BITS`, `NO_HEX_FP`, and rounding-mode configuration.
