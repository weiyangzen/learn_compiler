# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/expd2.h

## Purpose

`expd2.h` implements `_expd2`, the two-lane double vector helper for `e^x`. It performs logarithm-base-two range reduction, evaluates a power series, and scales by a synthetic power of two.

## Important APIs/Data Structures

- Public inline: `vector double _expd2(vector double x)`.
- Constant `LOG2E` and split `ln2_hi`/`ln2_lo` improve reduction precision.
- Factorial coefficients `f02` through `f12` support the exponential series.
- Optional `__SPU_EDP__` path evaluates two polynomial halves for better scheduling.

## Control Flow

The function computes `n = floor(x * log2(e) + 0.5)` using `_floord2`, subtracts `n * ln2` in high/low parts to get a small residual, evaluates a degree-12 exponential series on the residual, clamps the exponent to a safe scaling range, constructs two double powers `2^e1` and `2^e2`, and multiplies the polynomial result by both scaling factors.

## Dependencies

It includes `<spu_intrinsics.h>` and `floord2.h`. The scaling logic is embedded rather than calling `ldexpd2.h`.

## Integration Points

Scalar `_exp` wraps this vector function. `expm1d2.h` calls it for values outside its rational-approximation range, and double erf utilities use it in continued-fraction tails.

## Risks

Range reduction and exponent clamping are the main numerical risks. The `__SPU_EDP__` conditional produces a different evaluation order, so accuracy and performance can vary by target. Very large inputs depend on clamped scaling behavior rather than explicit standard exception handling.

## Test/Build Signals

Build tests should cover both `__SPU_EDP__` and non-EDP compilation where applicable. Runtime tests should include small residuals, large positive/negative inputs, values around multiples of ln(2), and consumers such as `_expm1d2`.
