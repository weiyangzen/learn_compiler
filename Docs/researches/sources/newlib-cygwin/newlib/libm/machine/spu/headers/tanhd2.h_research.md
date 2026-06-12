# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/tanhd2.h

## Purpose
Provides the SPU inline implementation layer for tanhd2, exposing `_tanhd2` to the machine-specific libm wrapper sources.

## Important APIs/Data Structures
Important API surface: `_tanhd2`. Important compile-time/data elements include `__SPU__`, `_TANHD2_H_`, `_TANHD2_H_ 1`, `TANH_TAY01   1.000000000000000000000000000000E0`, `TANH_TAY02  -3.333333333333333333333333333333E-1`, `TANH_TAY03   1.333333333333333333333333333333E-1`, `TANH_TAY04  -5.396825396825396825396825396825E-2`, `TANH_TAY05   2.186948853615520282186948853616E-2`, `_TANHD2_H_`, `TANH_TAY01`, `TANH_TAY02`, `TANH_TAY03`, `TANH_TAY04`, `TANH_TAY05`; these are used with SPU vector types such as `vec_float4`, `vec_double2`, and mask vectors when present in the source.

## Control Flow
The vector tanh path classifies magnitude lanes, uses polynomial/Taylor handling around small inputs, evaluates an exponential-based expression for the main range, and selects saturated or exceptional results with SPU masks.

## Dependencies
Includes `spu_intrinsics.h`, `expd2.h`, `divd2.h`. Internal calls/macros observed: `_tanhd2`, `spu_splats`, `spu_andc`, `spu_cmpgt`, `spu_mul`, `spu_madd`, `_expd2`, `_divd2`, `spu_sub`, `spu_add`, `spu_sel`, `spu_cmpeq`.

## Integration Points
Included by the corresponding SPU `.c` wrapper or by sibling SPU headers, making the inline routine part of the machine libm implementation rather than a separately linked object.

## Risks
Risks concentrate around exact IEEE edge cases, lane mask polarity, and SPU-specific type conversions. Header-only implementation also means any include-order or macro-guard problem can break multiple wrappers at compile time.

## Test/Build Signals
Build signal is successful compilation with `__SPU__` and the included helper headers available. Runtime signals should compare scalar and vector lanes for zeros, infinities, NaNs, boundary exponents, and representative normal inputs.

## Source Notes
The listed source has 162 lines. Local includes: `spu_intrinsics.h`, `expd2.h`, `divd2.h`. Local exported/defined functions detected: `_tanhd2`.

