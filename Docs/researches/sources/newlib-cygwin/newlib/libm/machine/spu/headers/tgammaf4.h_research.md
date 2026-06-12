# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/tgammaf4.h

## Purpose
Provides the SPU inline implementation layer for tgammaf4, exposing `_tgammaf4` to the machine-specific libm wrapper sources.

## Important APIs/Data Structures
Important API surface: `_tgammaf4`. Important compile-time/data elements include `__SPU__`, `_TGAMMAF4_H_`, `_TGAMMAF4_H_	1`, `pi`, `_TGAMMAF4_H_`; these are used with SPU vector types such as `vec_float4`, `vec_double2`, and mask vectors when present in the source.

## Control Flow
The vector gamma path evaluates argument regions with masks, uses truncation/reciprocal/exponential support for the approximation, handles integer and reflection-sensitive cases, then merges lane results with SPU select operations.

## Dependencies
Includes `spu_intrinsics.h`, `simdmath.h`, `recipf4.h`, `truncf4.h`, `expf4.h`, `logf4.h`, `divf4.h`, `sinf4.h`, `powf4.h`, `tgammad2.h`. Internal calls/macros observed: `_tgammaf4`, `spu_splats`, `spu_cmpgt`, `spu_andc`, `spu_sel`, `spu_add`, `_truncf4`, `spu_sub`, `spu_madd`, `_divf4`, `spu_mul`, `_recipf4`, `_powf4`, `_expf4`.

## Integration Points
Included by the corresponding SPU `.c` wrapper or by sibling SPU headers, making the inline routine part of the machine libm implementation rather than a separately linked object.

## Risks
Risks concentrate around exact IEEE edge cases, lane mask polarity, and SPU-specific type conversions. Header-only implementation also means any include-order or macro-guard problem can break multiple wrappers at compile time.

## Test/Build Signals
Build signal is successful compilation with `__SPU__` and the included helper headers available. Runtime signals should compare scalar and vector lanes for zeros, infinities, NaNs, boundary exponents, and representative normal inputs.

## Source Notes
The listed source has 230 lines. Local includes: `spu_intrinsics.h`, `simdmath.h`, `recipf4.h`, `truncf4.h`, `expf4.h`, `logf4.h`, `divf4.h`, `sinf4.h`, `powf4.h`, `tgammad2.h`. Local exported/defined functions detected: `_tgammaf4`.

