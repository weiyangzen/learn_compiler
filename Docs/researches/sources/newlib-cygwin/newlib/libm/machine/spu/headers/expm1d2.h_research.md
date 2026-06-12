# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/expm1d2.h

## Purpose

`expm1d2.h` implements `_expm1d2`, the two-lane double vector helper for `exp(x) - 1` with improved small-input accuracy.

## Important APIs/Data Structures

- Public inline: `vector double _expm1d2(vector double x)`.
- Coefficient sets `EXPM1_P0..P8` and `EXPM1_Q0..Q8` define a rational approximation.
- Includes `expd2.h` for direct exponential and `divd2.h` for rational division.

## Control Flow

The function marks lanes with `abs(x) > 1.0625` for direct computation. It computes `eresult = _expd2(x) - 1`, evaluates numerator and denominator polynomials for the rational approximation over the small interval, divides them with `_divd2`, and selects direct or rational results per lane.

## Dependencies

It depends on `<spu_intrinsics.h>`, `expd2.h`, and `divd2.h`. A volatile `xbug` workaround is present for a compiler issue involving `spu_cmp*` modifying arguments.

## Integration Points

Scalar `_expm1` wraps this vector function. It also shares `_expd2` with the wider double exponential and erf tail ecosystem.

## Risks

The threshold at `1.0625` is accuracy-sensitive. The compiler-bug workaround signals fragility with older SPU toolchains. Division accuracy and direct `_expd2` overflow behavior propagate into this helper.

## Test/Build Signals

Build tests should compile with the target GCC/SPU compiler that motivated the `volatile` workaround. Runtime tests should emphasize tiny inputs, values near `+-1.0625`, cancellation-sensitive cases, and large direct-exp paths.
