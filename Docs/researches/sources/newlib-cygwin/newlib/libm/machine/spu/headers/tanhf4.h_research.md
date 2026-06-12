# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/tanhf4.h

## Purpose
Provides the SPU inline implementation layer for tanhf4, exposing `_tanhf4` to the machine-specific libm wrapper sources.

## Important APIs/Data Structures
Important API surface: `_tanhf4`. Important compile-time/data elements include `__SPU__`, `_TANHF4_H_`, `_TANHF4_H_	1`, `_TANHF4_H_`; these are used with SPU vector types such as `vec_float4`, `vec_double2`, and mask vectors when present in the source.

## Control Flow
The vector tanh path classifies magnitude lanes, uses polynomial/Taylor handling around small inputs, evaluates an exponential-based expression for the main range, and selects saturated or exceptional results with SPU masks.

## Dependencies
Includes `spu_intrinsics.h`, `expf4.h`, `divf4.h`, `tanhd2.h`. Internal calls/macros observed: `_tanhf4`, `spu_splats`, `spu_andc`, `spu_cmpgt`, `spu_mul`, `spu_madd`, `_expf4`, `_divf4`, `spu_sub`, `spu_add`, `spu_sel`.

## Integration Points
Included by the corresponding SPU `.c` wrapper or by sibling SPU headers, making the inline routine part of the machine libm implementation rather than a separately linked object.

## Risks
Risks concentrate around exact IEEE edge cases, lane mask polarity, and SPU-specific type conversions. Header-only implementation also means any include-order or macro-guard problem can break multiple wrappers at compile time.

## Test/Build Signals
Build signal is successful compilation with `__SPU__` and the included helper headers available. Runtime signals should compare scalar and vector lanes for zeros, infinities, NaNs, boundary exponents, and representative normal inputs.

## Source Notes
The listed source has 136 lines. Local includes: `spu_intrinsics.h`, `expf4.h`, `divf4.h`, `tanhd2.h`. Local exported/defined functions detected: `_tanhf4`.

