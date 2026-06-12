# Research: sources/uclibc-ng/libc/sysdeps/linux/sparc64/soft-fp/s_scalblnl.c

## Purpose

`s_scalblnl.c` implements `__scalblnl`, scaling a `long double` by `2**exp` through exponent manipulation.

## Important APIs and Data Structures

The exported function is `long double __scalblnl(long double arg, int exp)`. It uses `FP_DECL_EX`, quad temporary `A`, class field `A_c`, exponent field `A_e`, and return variable `r`.

## Control Flow

The function unpacks `arg`, returns zero unchanged, returns NaN or infinity after handling exceptions, adds `exp` to `A_e` for normal values, packs the result with `FP_PACK_Q`, handles exceptions, and returns `r`.

## Dependencies

It depends on `soft-fp.h`, `quad.h`, and common pack logic for overflow, underflow, denormal, and rounding behavior.

## Integration Points

The function provides libm-style scaling for quad `long double`. It is structurally parallel to `__scalbnl` in this same directory.

## Risks

Risks include exponent overflow/underflow boundaries, denormal packing behavior, exception flag timing, and the parameter type being `int` despite the `scalblnl` name suggesting a long exponent in some libm APIs.

## Test and Build Signals

Signals include tests for scaling normal values up and down, zero, infinities, NaNs, denormal results, overflow, underflow, and inexact flags.
