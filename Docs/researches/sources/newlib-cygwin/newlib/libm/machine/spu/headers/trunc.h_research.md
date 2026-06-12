# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/trunc.h

## Purpose
Provides the SPU inline implementation layer for truncate toward zero, exposing `_trunc` to the machine-specific libm wrapper sources.

## Important APIs/Data Structures
Important API surface: `_trunc`. Important compile-time/data elements include `_TRUNC_H_`, `_TRUNC_H_	1`, `_TRUNC_H_`; these are used with SPU vector types such as `vec_float4`, `vec_double2`, and mask vectors when present in the source.

## Control Flow
The truncation helper inspects exponent/sign bits, builds masks for fractional fields, clears fractional bits for in-range finite values, and preserves sign or exceptional values through SPU selects.

## Dependencies
Includes `spu_intrinsics.h`, `headers/vec_literal.h`. Internal calls/macros observed: `_trunc`, `spu_promote`, `spu_shuffle`, `spu_and`, `spu_rlmask`, `spu_sub`, `spu_andc`, `spu_cmpgt`, `spu_or`, `spu_extract`.

## Integration Points
Included by the corresponding SPU `.c` wrapper or by sibling SPU headers, making the inline routine part of the machine libm implementation rather than a separately linked object.

## Risks
Risks concentrate around exact IEEE edge cases, lane mask polarity, and SPU-specific type conversions. Header-only implementation also means any include-order or macro-guard problem can break multiple wrappers at compile time.

## Test/Build Signals
Build signal is successful compilation with `__SPU__` and the included helper headers available. Runtime signals should compare scalar and vector lanes for zeros, infinities, NaNs, boundary exponents, and representative normal inputs.

## Source Notes
The listed source has 71 lines. Local includes: `spu_intrinsics.h`, `headers/vec_literal.h`. Local exported/defined functions detected: `_trunc`.

