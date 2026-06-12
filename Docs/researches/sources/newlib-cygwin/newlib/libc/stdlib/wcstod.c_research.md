# Research: sources/newlib-cygwin/newlib/libc/stdlib/wcstod.c

## Purpose
Implements wide-character floating conversion APIs `wcstod`, `wcstof`, locale variants, and reentrant variants by converting wide input to multibyte and delegating to `strtod`.

## Important APIs/Data Structures
Exports `_wcstod_l`, `_wcstod_r`, `_wcstof_r`, `wcstod_l`, `wcstod`, `wcstof_l`, and `wcstof`. Uses `mbstate_t`, `_wcsnrtombs_l`, `_malloc_r`, `_free_r`, and locale numeric decimal-point data.

## Control Flow
The worker skips locale whitespace, counts the multibyte length of the remaining wide string, allocates a buffer, converts into it, calls `_strtod_l`, then maps the returned multibyte end pointer back to a wide-character `endptr`, adjusting for multibyte decimal-point strings. `wcstof` wrappers cast from double and set `ERANGE` on float overflow.

## Dependencies
Includes `<wchar.h>`, `<wctype.h>`, `<locale.h>`, `<math.h>`, `mprec.h`, and locale conversion support. Depends on `strtod.c` and `wcsnrtombs.c`.

## Integration Points
Bridges wide-character APIs to the byte-oriented floating parser. `wcstold.c` duplicates the same general strategy for long double.

## Risks
The implementation converts the whole suffix after leading whitespace, which can allocate large temporary buffers. End-pointer correction assumes the only multibyte character in the accepted numeric sequence is the radix string.

## Test/Build Signals
Tests should cover leading whitespace, locale decimal points longer than one byte, invalid wide sequences, allocation failure, NaN/Inf, overflow/underflow, and `endptr` mapping.
