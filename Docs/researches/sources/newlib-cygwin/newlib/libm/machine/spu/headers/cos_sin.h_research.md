# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/cos_sin.h

## Purpose
This header provides shared SPU range-reduction constants and macros for sine/cosine implementations. It is part of the SPU libm header-backed implementation style, where inline helpers are included by small `.c` wrappers or by neighboring SPU headers.

## Important APIs/Data Structures
The file defines none and macros/constants `COMPUTE_COS_SIN`, `COMPUTE_COS_SIN_F`, `COS_00`, `COS_02`, `COS_04`, `COS_06`, `COS_08`, `COS_10`, `COS_12`, `COS_14`, `MOD_PI_OVER_FOUR`, `MOD_PI_OVER_FOUR_F`, `M_FOUR_OVER_PI`, `M_PI_OVER_2`, `M_PI_OVER_2F_HI`, `M_PI_OVER_2F_LO`, `M_PI_OVER_2_HI`, `M_PI_OVER_2_LO`. It includes none. The important data structures are SPU scalar or vector floating-point values, especially `vector double`, `vector float`, and mask vectors when present.

## Control Flow
The control flow is inline and compile-time guarded by include guards such as `_COS_SIN_H_`. The macro body performs range-reduction arithmetic and leaves the surrounding sine/cosine helper to use the produced reduced argument and quadrant or octant index. Notable algorithm signals in this file are Taylor-series coefficients, fused multiply-add evaluation, negative multiply-subtract, range reduction, octant selection.

## Dependencies
Direct dependencies are `the `__SPU__` target guard`. The file also depends on the caller compiling for the expected SPU ABI and honoring any domain/error-mode macros visible in this header.

## Integration Points
This header is consumed by SPU libm sources to implement public math symbols. It may call or be called by other listed SPU headers through inline helper names, and it integrates with `Makefile.inc` indirectly through the `.c` files that include these headers.

## Risks
Numerical kernels here are sensitive to polynomial coefficients, range-reduction thresholds, signed-zero behavior, NaN propagation, and SPU vector mask layout. Scalar wrappers add a second risk: public error signaling depends on whether `_IEEE_LIBM` disables domain checks.

## Test/Build Signals
Build signals are successful SPU compilation with the include guard active and all included headers reachable. Runtime or simulator tests should compare results against reference libm values near boundaries, domain limits, infinities/NaNs where the helper handles them, and representative vector lanes for vector helpers.
