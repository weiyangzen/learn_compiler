# Research: sources/newlib-cygwin/newlib/libc/stdlib/lldiv.c

## Purpose

`lldiv.c` implements the C99 quotient/remainder helper for `long long` division.

## Important APIs/Data Structures

- `lldiv(long long numer, long long denom)` returns an `lldiv_t` result.
- `lldiv_t.quot` and `lldiv_t.rem` carry the quotient and remainder using the layout declared by `<stdlib.h>`.

## Control Flow

The function computes quotient and remainder using `/` and `%`, stores them into `lldiv_t`, and returns the result. It does not normalize signs itself; the quotient truncation direction and remainder sign are exactly those provided by the C compiler for signed `long long` division.

## Dependencies

`stdlib.h` provides `lldiv_t` and the function declaration.

## Integration Points

This is the `long long` counterpart to `div`, `ldiv`, and `imaxdiv`. It gives callers a standard struct-return API when both quotient and remainder are needed without performing the division twice in user code.

## Risks

- Division by zero and `LLONG_MIN / -1` retain C operator hazards.
- Callers depend on the `lldiv_t` ABI from `<stdlib.h>`, so field names, types, and struct return conventions must remain consistent across the library and headers.

## Test/Build Signals

Tests should cover positive/negative combinations, exact division, nonzero remainders, zero numerator, and struct field compatibility. ABI-sensitive tests should compile a caller against `<stdlib.h>` and link it to this object to verify return-value layout.
