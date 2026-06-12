# Research: sources/newlib-cygwin/newlib/libc/stdlib/gdtoa-gdtoa.c

## Purpose

`gdtoa-gdtoa.c` implements David Gay's general binary-floating-to-decimal conversion path used when `_USE_GDTOA` is enabled. It converts an arbitrary floating representation described by `FPI`, a binary exponent, and significand words into the digit string and decimal point contract expected by dtoa-style callers.

## Important APIs/Data Structures

- `gdtoa(struct _reent *ptr, FPI *fpi, int be, ULong *bits, int *kindp, int mode, int ndigits, int *decpt, char **rve)` is the main exported conversion routine.
- `bitstob()` converts caller-supplied significand words into a `_Bigint` while returning the actual bit length.
- `FPI`, `_Bigint`/`Bigint`, `U`, `STRTOG_*` result flags, `ULong`, and the mprec allocation helpers are the central data structures/macros.

## Control Flow

The function first handles zero, finite, infinity, and NaN classes through `kindp`. Finite values are normalized into a `_Bigint`, trailing binary zeroes are stripped, a decimal exponent estimate is computed, and then the selected mode chooses between shortest, ecvt-like, fcvt-like, and debug-oriented digit generation. Fast floating arithmetic is attempted for small/simple cases, while harder rounding cases build scaled `_Bigint` values for the numerator, denominator, and rounding margins. The final section rounds, trims suppressed trailing zeroes, sets `decpt`/`rve`, frees temporary big integers, and records inexact status in `kindp`.

## Dependencies

`newlib.h` and `sys/config.h` gate platform configuration; `gdtoaimp.h` supplies mprec, dtoa allocation, endian/IEEE macros, rounding constants, and hidden symbol remapping. The implementation depends on `_reent` mprec storage through `Balloc`, `Bfree`, `i2b`, `multadd`, `pow5mult`, `lshift`, `cmp`, `diff`, `quorem`, `b2d`, and related helpers.

## Integration Points

`_ldtoa_r` in `gdtoa-ldtoa.c` and other gdtoa users feed this routine after classifying a floating value and packing its significand into `ULong` words. Returned strings are allocated through the gdtoa/dtoa result allocator and released through `freedtoa`. The `kindp` flags connect conversion results back to strtod/gdtoa style inexact and special-value reporting.

## Risks

- Correctness depends on the exact `FPI` metadata, binary exponent, bit packing order, and floating classification supplied by the caller.
- The code has many rounding-mode and boundary paths; off-by-one errors affect only hard cases near decimal halfway boundaries.
- Temporary `_Bigint` allocation failures must unwind without leaking partially built values.
- The file is compiled only under `_USE_GDTOA`, so stale assumptions can hide until that configuration is exercised.

## Test/Build Signals

Build coverage requires `_USE_GDTOA` plus a target whose `gdtoaimp.h` floating macros are valid. Runtime signals should include zero, denormal, normal, exact powers of ten, halfway rounding cases under all `FLT_ROUNDS` modes, infinity, NaN, and modes 0 through 9. Memory-checking should verify that dtoa result storage and every temporary `_Bigint` are released on normal and failure paths.
