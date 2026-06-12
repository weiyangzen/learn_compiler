# Research: sources/newlib-cygwin/newlib/libc/stdlib/strtodg.c

## Purpose
Provides the generalized gdtoa conversion engine `_strtodg_l` used for extended floating formats, especially long double conversions in `strtorx.c` and `strtorQ.c`.

## Important APIs/Data Structures
Exports `_strtodg_l(struct _reent *, const char *, char **, FPI *, Long *, __ULong *, locale_t)` when `_HAVE_LONG_DOUBLE` and not `_LDBL_EQ_DBL`. Uses `FPI` format descriptions, `_Bigint` arithmetic, return flags such as `STRTOG_Normal`, and helper routines like `sum`, `rshift`, `increment`, `decrement`, `rvOK`, and `set_ones`.

## Control Flow
The function parses sign, decimal or hexadecimal digits, locale radix, and optional exponent, handles infinity/NaN cases, estimates a floating value, then refines and rounds using big-integer comparisons until it can emit mantissa bits and an exponent. It marks overflow, underflow, exactness, and sign in the return code.

## Dependencies
Depends on `mprec.h`, `gdtoa.h`, `locale.h`, `<errno.h>`, and many gdtoa arithmetic helpers such as `Balloc`, `Bfree`, `lshift`, `diff`, `d2b`, and `copybits`.

## Integration Points
Called by `_strtorx_l` for 80-bit long double and `_strtorQ_l` for 128-bit long double. It is the architecture-neutral conversion core below format-specific bit packing.

## Risks
Only compiled for long-double formats requiring gdtoa. Correctness is sensitive to `FPI` bounds, denormal handling, locale radix parsing, and exact/inexact flag propagation.

## Test/Build Signals
Long-double test suites should cover 80-bit and 128-bit normal, denormal, halfway, overflow, underflow, hex, infinity, and NaN inputs. Build should verify this file is excluded when `_LDBL_EQ_DBL`.
