# Research: sources/newlib-cygwin/newlib/libc/stdlib/__adjust.c

## Purpose
`__adjust.c` scales a parsed floating accumulator by a decimal exponent and applies the sign for older atof-style conversion support.

## Important APIs/Data Structures
`__adjust(struct _reent *, double *acc, int dexp, int sign)` returns the adjusted `double`. It uses conversion constants `MAXE`, `MINE`, `HUGE_VAL`, and helper `__exp10` from `std.h`.

## Control Flow
The function checks exponent overflow and underflow, setting reentrant `errno` to `ERANGE` and returning signed infinity or zero. Otherwise it copies `*acc`, applies the sign, returns directly for zero exponent, divides by `10**abs(dexp)` for negative exponent, or multiplies by `10**dexp` for positive exponent.

## Dependencies
It depends on `_ansi.h`, `reent.h`, `std.h`, `_REENT_ERRNO`, `ERANGE`, `HUGE_VAL`, and `__exp10`.

## Integration Points
This helper supports decimal-string-to-floating conversion code that accumulates digits separately from exponent scaling.

## Risks
The exponent bounds are coarse constants rather than full IEEE rounding analysis. Returning `0.0` for underflow loses sign information in this helper. Recursive `__exp10` behavior affects large exponent cost.

## Test/Build Signals
Tests should cover positive and negative signs, zero exponent, exponent overflow, exponent underflow, and `errno == ERANGE` on range failures.
