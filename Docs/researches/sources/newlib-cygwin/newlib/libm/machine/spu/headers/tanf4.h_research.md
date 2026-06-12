# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/tanf4.h

## Purpose
Provides the SPU inline implementation layer for tanf4, exposing `_tanf4` to the machine-specific libm wrapper sources.

## Important APIs/Data Structures
Important API surface: `_tanf4`. Important compile-time/data elements include `__SPU__`, `_TANF4_H_`, `_TANF4_H_	1`, `_TANF4_H_`; these are used with SPU vector types such as `vec_float4`, `vec_double2`, and mask vectors when present in the source.

## Control Flow
The function range-reduces each lane modulo pi/4, computes paired sine and cosine values, selects numerator/denominator by octant, applies an octant-derived sign toggle, and divides with the SPU vector division helper.

## Dependencies
Includes `spu_intrinsics.h`, `cos_sin.h`, `divf4.h`. Internal calls/macros observed: `_tanf4`, `spu_sl`, `spu_and`, `spu_cmpeq`, `spu_sel`, `spu_xor`, `_divf4`.

## Integration Points
Included by the corresponding SPU `.c` wrapper or by sibling SPU headers, making the inline routine part of the machine libm implementation rather than a separately linked object.

## Risks
Risks concentrate around exact IEEE edge cases, lane mask polarity, and SPU-specific type conversions. Header-only implementation also means any include-order or macro-guard problem can break multiple wrappers at compile time.

## Test/Build Signals
Build signal is successful compilation with `__SPU__` and the included helper headers available. Runtime signals should compare scalar and vector lanes for zeros, infinities, NaNs, boundary exponents, and representative normal inputs.

## Source Notes
The listed source has 101 lines. Local includes: `spu_intrinsics.h`, `cos_sin.h`, `divf4.h`. Local exported/defined functions detected: `_tanf4`.

