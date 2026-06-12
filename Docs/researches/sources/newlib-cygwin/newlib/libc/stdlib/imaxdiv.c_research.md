# Research: sources/newlib-cygwin/newlib/libc/stdlib/imaxdiv.c

## Purpose

`imaxdiv.c` implements C99 `imaxdiv()` quotient/remainder division for `intmax_t`.

## Important APIs/Data Structures

- `imaxdiv(intmax_t numer, intmax_t denom)` returns an `imaxdiv_t` with `.quot` and `.rem` fields.

## Control Flow

The function computes quotient and remainder with the C `/` and `%` operators and stores them in an `imaxdiv_t` result before returning by value.

## Dependencies

`inttypes.h` and `stdint.h` define `intmax_t` and `imaxdiv_t`; `sys/cdefs.h` supplies portability declarations.

## Integration Points

This is the widest-integer member of the `div`, `ldiv`, and `lldiv` helper family and shares the compiler's signed-division semantics.

## Risks

- Division by zero and the `INTMAX_MIN / -1` overflow case retain the underlying C operator hazards.
- ABI layout of `imaxdiv_t` must match `<inttypes.h>`.

## Test/Build Signals

Tests should cover positive and negative numerator/denominator combinations, zero numerator, exact division, nonzero remainders, and ABI compatibility with callers compiled against `<inttypes.h>`.
