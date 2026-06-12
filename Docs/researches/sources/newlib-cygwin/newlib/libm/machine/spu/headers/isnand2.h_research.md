# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/isnand2.h

## Purpose

`isnand2.h` implements `_isnand2`, the two-lane double vector NaN classifier. It returns an all-ones lane for NaN and zero otherwise.

## Important APIs/Data Structures

- Public inline: `vector unsigned long long _isnand2(vector double x)`.
- Non-EDP path uses signless bit masks, exponent comparison with `0x7FF`, low-word checks, and high-word promotion.
- `__SPU_EDP__` path uses `spu_testsv(x, SPU_SV_NAN)`.

## Control Flow

Without EDP, the function clears sign bits, compares the high exponent word against the max exponent pattern, detects either exponent greater than max or exponent equal max with nonzero low/mantissa bits, ORs the predicates, and shuffles high-word results into 64-bit lanes. With EDP it delegates to the SPU test intrinsic.

## Dependencies

It depends on `<spu_intrinsics.h>` and is guarded by `__SPU__`.

## Integration Points

Scalar `_isnan` wraps this vector classifier. Other double vector math can use the all-ones mask directly for selection.

## Risks

The non-EDP bit test must correctly combine high and low 32-bit words for each double. EDP and non-EDP paths may differ if hardware classification semantics differ for signaling NaNs or denorms.

## Test/Build Signals

Build tests should cover both `__SPU_EDP__` configurations when possible. Runtime tests should classify quiet NaNs, signaling NaNs if representable, infinities, normals, zeros, and denorms.
