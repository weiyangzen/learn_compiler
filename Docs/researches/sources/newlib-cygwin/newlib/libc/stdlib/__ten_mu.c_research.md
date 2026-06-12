# Research: sources/newlib-cygwin/newlib/libc/stdlib/__ten_mu.c

## Purpose
`__ten_mu.c` provides a digit-accumulation helper for decimal-to-floating parsing.

## Important APIs/Data Structures
`__ten_mul(double *acc, int digit)` multiplies the accumulator by 10, adds one digit, and returns 0.

## Control Flow
The function updates `*acc` in place with `*acc *= 10` and `*acc += digit`, then returns zero to report no detected overflow.

## Dependencies
It depends on `_ansi.h` and `std.h`.

## Integration Points
It is used with `__adjust`-style parsing flows where digits are accumulated before decimal exponent scaling.

## Risks
Overflow is not detected despite the return code convention; callers must rely on later range checks. Precision loss accumulates in `double` rather than an integer big-precision accumulator.

## Test/Build Signals
Tests should cover sequential digit accumulation and confirm the helper always returns 0, with overflow/range handled by later conversion stages.
