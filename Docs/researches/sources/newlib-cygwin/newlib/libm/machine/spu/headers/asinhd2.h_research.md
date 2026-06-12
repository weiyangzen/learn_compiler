# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/asinhd2.h

## Purpose
This header implements the SPU vector math helper `_asinhd2`. It is part of the SPU libm header-backed implementation style, where inline helpers are included by small `.c` wrappers or by neighboring SPU headers.

## Important APIs/Data Structures
The file defines `_asinhd2` and macros/constants `SDM_ASINHD2_MAC01`, `SDM_ASINHD2_MAC03`, `SDM_ASINHD2_MAC05`, `SDM_ASINHD2_MAC07`, `SDM_ASINHD2_MAC09`, `SDM_ASINHD2_MAC11`, `SDM_ASINHD2_MAC13`, `SDM_ASINHD2_MAC15`, `SDM_ASINHD2_MAC17`, `_ASINHD2_H_`. It includes `<spu_intrinsics.h>`, `"logd2.h"`, `"sqrtd2.h"`. The important data structures are SPU scalar or vector floating-point values, especially `vector double`, `vector float`, and mask vectors when present.

## Control Flow
The control flow is inline and compile-time guarded by include guards such as `_ASINHD2_H_`. As a vector or scalar kernel, it evaluates argument transforms, comparisons, polynomial or arithmetic stages, and mask-based result selection directly in the inline function. Notable algorithm signals in this file are Taylor-series coefficients, square-root transform, fused multiply-add evaluation, vector comparisons, mask-based selection, infinity handling.

## Dependencies
Direct dependencies are `the `__SPU__` target guard`, `SPU intrinsic types and operations`. The file also depends on the caller compiling for the expected SPU ABI and honoring any domain/error-mode macros visible in this header.

## Integration Points
This header is consumed by SPU libm sources to implement public math symbols. It may call or be called by other listed SPU headers through inline helper names, and it integrates with `Makefile.inc` indirectly through the `.c` files that include these headers.

## Risks
Numerical kernels here are sensitive to polynomial coefficients, range-reduction thresholds, signed-zero behavior, NaN propagation, and SPU vector mask layout. Scalar wrappers add a second risk: public error signaling depends on whether `_IEEE_LIBM` disables domain checks.

## Test/Build Signals
Build signals are successful SPU compilation with the include guard active and all included headers reachable. Runtime or simulator tests should compare results against reference libm values near boundaries, domain limits, infinities/NaNs where the helper handles them, and representative vector lanes for vector helpers.
