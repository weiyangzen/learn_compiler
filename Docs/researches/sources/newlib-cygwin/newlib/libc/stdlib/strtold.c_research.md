# Research: sources/newlib-cygwin/newlib/libc/stdlib/strtold.c

## Purpose
Implements `strtold`, `strtold_l`, and `_strtold_r` when long double support is enabled, selecting the correct conversion path for the platform long-double format.

## Important APIs/Data Structures
Internal `_strtold_impl` dispatches based on `_LDBL_EQ_DBL`, `LDBL_MANT_DIG == 64`, or `LDBL_MANT_DIG == 113`. It uses `_strtod_l`, `_strtorx_l`, or `_strtorQ_l`.

## Control Flow
For double-equivalent long double, it delegates to `_strtod_l`. For 80-bit or 128-bit long double, it computes `FLT_ROUNDS` where supported, calls the format-specific converter into a `long double` result buffer, and returns it. Unsupported formats warn and fall back to double conversion.

## Dependencies
Uses `<stdlib.h>`, `local.h`, `mprec.h`, `../locale/setlocale.h`, `_strtorx_l`, `_strtorQ_l`, and architecture-specific x87 control-word reading on x86 except Intel MCU.

## Integration Points
Sits above `strtod.c`, `strtorx.c`, and `strtorQ.c`. Wide long-double conversion in `wcstold.c` eventually calls `strtold_l`.

## Risks
Long-double ABI differences are the main risk. Rounding-mode detection only has explicit x87 handling in this file; other platforms default `FLT_ROUNDS` to 0.

## Test/Build Signals
Build matrix should cover `_HAVE_LONG_DOUBLE`, `_LDBL_EQ_DBL`, 80-bit, and 128-bit formats. Tests should include precision beyond double, rounding modes, overflow/underflow, and locale variants.
