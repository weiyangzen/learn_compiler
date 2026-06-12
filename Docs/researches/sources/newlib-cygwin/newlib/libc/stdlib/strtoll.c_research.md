# Research: sources/newlib-cygwin/newlib/libc/stdlib/strtoll.c

## Purpose
Implements `strtoll`, `strtoll_l`, and `_strtoll_r` for conversion to `long long`.

## Important APIs/Data Structures
Internal `_strtoll_l` accumulates into `unsigned long long` and clamps to `LONG_LONG_MIN` or `LONG_LONG_MAX` on overflow.

## Control Flow
The function skips locale whitespace, reads sign and optional hex prefix, chooses base, computes signed cutoff/cutlim, scans ASCII digits and letters, detects overflow through the `any` state, sets `ERANGE` on overflow, applies sign, and updates `endptr`.

## Dependencies
Includes `<limits.h>`, `<ctype.h>`, `<errno.h>`, `<stdlib.h>`, `<reent.h>`, and locale support.

## Integration Points
Provides the real reentrant implementation; `strtoll_r.c` is only a dummy file in this tree. Mirrors `strtol.c` for wider integer range.

## Risks
No explicit base validation appears before cutoff division, so callers rely on expected standard inputs. Digit recognition is ASCII-only.

## Test/Build Signals
Tests should cover signed long-long boundaries, overflow/underflow, bases 2..36, base autodetection, `endptr`, and locale whitespace.
