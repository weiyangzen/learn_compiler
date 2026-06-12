# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/isnanf4.h

## Purpose

`isnanf4.h` implements `_isnanf4`, the four-lane float vector NaN classifier, but on this SPU path it always returns zero because single-precision NaNs are documented as unsupported.

## Important APIs/Data Structures

- Public inline: `vector unsigned int _isnanf4(vector float x)`.
- The argument is marked `__attribute__((__unused__))`.
- Returns `spu_splats((unsigned int)0)`.

## Control Flow

There is no inspection of the input. Every lane is reported as not NaN.

## Dependencies

It depends on `<spu_intrinsics.h>` and is guarded by `__SPU__`.

## Integration Points

Scalar `_isnanf` wraps this vector helper. Any float math code relying on NaN classification inherits the target assumption that NaNs do not exist for single precision.

## Risks

This intentionally differs from IEEE float environments. If the target/toolchain begins preserving single-precision NaN encodings, this helper would become observably wrong.

## Test/Build Signals

Runtime tests should assert zero for ordinary values and document zero for any NaN bit patterns available on the target. Build tests should ensure the unused-argument attribute is accepted.
