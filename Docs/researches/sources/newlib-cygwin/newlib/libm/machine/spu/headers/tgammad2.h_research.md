# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/tgammad2.h

## Purpose
Provides the SPU inline implementation layer for tgammad2, exposing `_tgammad2` to the machine-specific libm wrapper sources.

## Important APIs/Data Structures
Important API surface: `_tgammad2`. Important compile-time/data elements include `__SPU__`, `_TGAMMAD2_H_`, `_TGAMMAD2_H_	1`, `STIRLING_00   1.000000000000000000000000000000000000E0`, `STIRLING_01   8.333333333333333333333333333333333333E-2`, `STIRLING_02   3.472222222222222222222222222222222222E-3`, `STIRLING_03  -2.681327160493827160493827160493827160E-3`, `STIRLING_04  -2.294720936213991769547325102880658436E-4`, `pi`, `_TGAMMAD2_H_`, `STIRLING_00`, `STIRLING_01`, `STIRLING_02`, `STIRLING_03`; these are used with SPU vector types such as `vec_float4`, `vec_double2`, and mask vectors when present in the source.

## Control Flow
The vector gamma path evaluates argument regions with masks, uses truncation/reciprocal/exponential support for the approximation, handles integer and reflection-sensitive cases, then merges lane results with SPU select operations.

## Dependencies
Includes `spu_intrinsics.h`, `simdmath.h`, `recipd2.h`, `truncd2.h`, `expd2.h`, `logd2.h`, `divd2.h`, `sind2.h`, `powd2.h`. Internal calls/macros observed: `_tgammad2`, `spu_splats`, `spu_cmpgt`, `spu_andc`, `spu_sel`, `spu_add`, `_truncd2`, `spu_sub`, `spu_madd`, `_divd2`, `spu_mul`, `_recipd2`, `_powd2`, `_expd2`.

## Integration Points
Included by the corresponding SPU `.c` wrapper or by sibling SPU headers, making the inline routine part of the machine libm implementation rather than a separately linked object.

## Risks
Risks concentrate around exact IEEE edge cases, lane mask polarity, and SPU-specific type conversions. Header-only implementation also means any include-order or macro-guard problem can break multiple wrappers at compile time.

## Test/Build Signals
Build signal is successful compilation with `__SPU__` and the included helper headers available. Runtime signals should compare scalar and vector lanes for zeros, infinities, NaNs, boundary exponents, and representative normal inputs.

## Source Notes
The listed source has 290 lines. Local includes: `spu_intrinsics.h`, `simdmath.h`, `recipd2.h`, `truncd2.h`, `expd2.h`, `logd2.h`, `divd2.h`, `sind2.h`, `powd2.h`. Local exported/defined functions detected: `_tgammad2`.

