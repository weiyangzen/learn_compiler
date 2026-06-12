# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/dom_chkd_less_than.h

## Purpose

`sources/newlib-cygwin/newlib/libm/machine/spu/headers/dom_chkd_less_than.h` provides a scalar-use domain checker for SPU double math wrappers. It sets `errno` to `EDOM` when `vx < vc` while preserving the existing `errno` value otherwise.

## Important APIs/Data Structures

- Public inline: `void dom_chkd_less_than(vector double vx, vector double vc)`.
- Uses `spu_cmpgt` or `spu_cmpabsgt` to create a vector predicate.
- Uses a vector `fail` filled with `EDOM` and `spu_sel` to choose between current `errno` and the domain error.

## Control Flow

The checker evaluates the vector predicate, splats the current scalar `errno`, selects `EDOM` for failing lanes, and extracts lane 0 back into `errno`. The comments state this is for scalar use only, so all vector lanes are expected to contain the same scalar value.

## Dependencies

It depends on `<errno.h>` and SPU comparison/select intrinsics supplied by the including compilation environment. There is no include guard in these small helper headers.

## Integration Points

These helpers are intended to be included by scalar math functions that compute in vectors but need newlib-compatible `errno` side effects for domain violations.

## Risks

The implementation assumes duplicated scalar values across vector lanes; using it for true SIMD inputs can report only lane 0. Accessing `errno` may expand to a function call in newlib, so the checker is not strictly branchless or free of side effects.

## Test/Build Signals

Compile tests should include the header from an SPU math translation unit. Runtime signals are `errno == EDOM` for failing scalar-domain inputs and unchanged `errno` for valid inputs.
