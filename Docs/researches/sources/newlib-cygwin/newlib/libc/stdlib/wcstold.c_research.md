# Research: sources/newlib-cygwin/newlib/libc/stdlib/wcstold.c

## Purpose
Implements wide-character long-double conversion, delegating to `wcstod_l` when long double equals double and otherwise converting to multibyte before calling `strtold_l`.

## Important APIs/Data Structures
Exports `wcstold_l` and `wcstold`. Uses `mbstate_t`, `_wcsnrtombs_l`, `strtold_l`, locale decimal-point data, and heap buffers allocated with `malloc`.

## Control Flow
For `_LDBL_EQ_DBL`, it returns `wcstod_l`. Otherwise it skips wide whitespace, counts and converts the wide suffix to multibyte, calls `strtold_l`, adjusts `endptr` for multibyte decimal points, frees the buffer, and returns the long double.

## Dependencies
Includes `<stdlib.h>`, `<string.h>`, `<wchar.h>`, `<wctype.h>`, `<locale.h>`, `local.h`, and locale support. Depends on `wcsnrtombs.c` and `strtold.c`.

## Integration Points
Wide front-end for the long-double parser selected in `strtold.c`.

## Risks
Uses global `_REENT` and plain `malloc/free` rather than an explicit reentrant pointer. It calls `iswspace` rather than `iswspace_l` while otherwise accepting a locale parameter.

## Test/Build Signals
Tests should cover `_LDBL_EQ_DBL` and extended long-double builds, locale decimal points, large suffix allocation, invalid wide sequences, `endptr`, and precision beyond double.
