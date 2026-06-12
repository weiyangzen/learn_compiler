# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/expf.h

## Purpose

`expf.h` provides scalar single-precision base-e exponential `_expf` by delegating to the scalar base-two helper. It is intentionally a thin conversion layer.

## Important APIs/Data Structures

- Public inline: `float _expf(float x)`.
- Includes `exp2f.h`.
- Defines `M_LOG2E` when absent and computes `_exp2f(M_LOG2E * x)`.

## Control Flow

There is no local polynomial or range reduction. The function multiplies by `log2(e)` and returns the result of `_exp2f`.

## Dependencies

It depends on `exp2f.h`, including that header's constants, bit-level exponent construction, and overflow/underflow behavior.

## Integration Points

Scalar SPU `expf` callers reach `_exp2f` through this header; any change in `_exp2f` changes `_expf` as well.

## Risks

Accuracy depends on the single multiplication by `M_LOG2E` before `_exp2f` reduction. Edge-case behavior is inherited from `_exp2f`, including clamped overflow and underflow masking.

## Test/Build Signals

Build validation is simple include coverage with `exp2f.h`. Runtime tests should compare `_expf(x)` against reference `expf` for small values, large overflow/underflow thresholds, and values that map near integer powers of two after scaling.
