# Research: sources/newlib-cygwin/newlib/libc/stdlib/wcstoul.c

## Purpose
Implements wide-character conversion to `unsigned long`.

## Important APIs/Data Structures
Exports `_wcstoul_l`, `_wcstoul_r`, `wcstoul_l`, and `wcstoul`. Uses `unsigned long` accumulation and `ULONG_MAX` cutoff/cutlim.

## Control Flow
The parser skips wide locale whitespace, accepts optional sign, handles optional `0x`, defaults base, scans ASCII wide digits/letters, detects overflow, applies unsigned negation for negative input, sets `ERANGE` on overflow, and updates `endptr`.

## Dependencies
Includes `<limits.h>`, `<wctype.h>`, `<wchar.h>`, `<errno.h>`, `<stdlib.h>`, `<reent.h>`, and locale support.

## Integration Points
Wide counterpart of `strtoul.c`; also a narrower analogue of wide maximum-width conversion files.

## Risks
Invalid base is not guarded before division. Locale digit support is not implemented beyond whitespace classification.

## Test/Build Signals
Tests should cover unsigned boundaries, overflow, negative input wrapping, base prefixes, no conversion, wide whitespace, and `endptr`.
