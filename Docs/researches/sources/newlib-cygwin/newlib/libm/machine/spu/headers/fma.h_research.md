# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/fma.h

## Purpose

`fma.h` implements scalar double `_fma` as a direct SPU fused multiply-add helper.

## Important APIs/Data Structures

- Public inline: `double _fma(double x, double y, double z)`.
- Promotes the three scalar inputs to `vec_double2`.
- Computes `spu_madd(vx, vy, vz)` and extracts lane 0.

## Control Flow

There is no software fallback or polynomial path; the function simply delegates to the SPU multiply-add intrinsic.

## Dependencies

It depends on `<spu_intrinsics.h>`.

## Integration Points

This helper backs scalar double fused multiply-add calls for the SPU libm headers.

## Risks

Semantics depend on whether `spu_madd` provides the desired fused rounding for double on the target mode. Special values are not handled separately.

## Test/Build Signals

Build tests should confirm double vector intrinsics are available. Runtime tests should include cancellation cases that distinguish fused from separate multiply/add, plus infinities and NaNs where supported.
