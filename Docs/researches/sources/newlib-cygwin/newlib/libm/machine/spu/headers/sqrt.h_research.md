# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/sqrt.h

## Purpose
This scalar header provides `_sqrt` without the space as an inline SPU libm front end, delegating to the double-vector implementation while applying domain checking when `_IEEE_LIBM` is not selected. The file is 135 lines long and belongs to the SPU machine-specific newlib libm header set.

## Important APIs/Data Structures
Exports `_sqrt`. Important data structures are include guard `_SQRT_H_`, double-lane SPU vector values, float-lane SPU vector values, integer bit masks/shuffle vectors, 64-bit lane masks. Includes: `spu_intrinsics.h`, `headers/vec_literal.h`, `headers/dom_chkd_less_than.h`. The local scan found 1 preprocessor definitions.

Detected callable surface:
- `* double _sqrt(double in)`

## Control Flow
Control flow promotes the scalar into a double vector, computes the vector result, optionally calls `dom_chkd_less_than` for non-IEEE domain handling, and extracts lane 0. The `_IEEE_LIBM` guard controls whether domain diagnostics are compiled in.

## Dependencies
direct includes `spu_intrinsics.h`, `headers/vec_literal.h`, `headers/dom_chkd_less_than.h`; compiled in the newlib SPU machine libm header layer.

## Integration Points
Integration point is scalar newlib libm on SPU: the public scalar function can map to this `_name` inline helper, reusing vector implementations for lane 0 and preserving scalar ABI behavior.

## Risks
The implementation is tightly coupled to SPU vector intrinsics and IEEE bit layouts; host builds without the expected compiler support will fail or silently change behavior if substituted. Domain behavior differs under `_IEEE_LIBM`; tests must cover both checked and unchecked builds.

## Test/Build Signals
No tests or build scripts are defined in this header. The observable build signal is successful inclusion/compilation with the SPU toolchain and the referenced headers available. Numeric tests should include nominal positive inputs, domain failures, zero, denormal-scale values where supported, and polynomial/range-switch boundaries.
