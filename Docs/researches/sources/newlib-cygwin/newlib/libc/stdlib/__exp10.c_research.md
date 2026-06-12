# Research: sources/newlib-cygwin/newlib/libc/stdlib/__exp10.c

## Purpose
`__exp10.c` computes powers of ten for internal decimal floating conversion helpers.

## Important APIs/Data Structures
`__exp10(unsigned x)` returns `10**x` as `double`. It uses a small static `powtab` for exponents 0 through 4.

## Control Flow
The function returns a table value for small exponents, multiplies by 10 and recurses for odd exponents, or recursively computes half the exponent and squares it for even exponents.

## Dependencies
It depends on `_ansi.h` and `std.h` declarations.

## Integration Points
`__adjust` uses it to scale decimal accumulators. It is part of the older conversion helper cluster alongside `__ten_mul`.

## Risks
Recursive exponentiation can overflow to infinity according to host double semantics and does not set `errno` itself. Large exponents rely on caller-side bounds checks.

## Test/Build Signals
Tests should check exact table values, odd/even recursive paths, and caller behavior through `__adjust` for range handling.
