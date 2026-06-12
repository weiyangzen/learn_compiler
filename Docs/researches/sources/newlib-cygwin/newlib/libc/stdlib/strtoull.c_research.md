# Research: sources/newlib-cygwin/newlib/libc/stdlib/strtoull.c

## Purpose
Implements `strtoull`, `strtoull_l`, and `_strtoull_r` for conversion to `unsigned long long`.

## Important APIs/Data Structures
Internal `_strtoull_l` accumulates in `unsigned long long` and checks against `ULONG_LONG_MAX`.

## Control Flow
The function skips locale whitespace, accepts optional sign, handles hex prefixes, chooses base, scans digits/letters up to base 36, detects overflow using cutoff/cutlim, sets `ERANGE` on overflow, applies unsigned negation for negative input, and sets `endptr`.

## Dependencies
Includes `<limits.h>`, `<ctype.h>`, `<errno.h>`, `<stdlib.h>`, `<reent.h>`, and locale support.

## Integration Points
Provides the real `_strtoull_r`; `strtoull_r.c` is a dummy placeholder. Mirrors `strtoul.c` for wider range.

## Risks
Invalid base behavior is not guarded locally before cutoff division. The accepted negative-sign behavior may surprise callers expecting unsigned syntax only.

## Test/Build Signals
Tests should cover `ULLONG_MAX`, overflow, negative strings, base autodetection, `endptr`, and locale whitespace.
