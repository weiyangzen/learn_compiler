# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/tanh.h

## Purpose
Provides the SPU inline implementation layer for hyperbolic tangent, exposing `_tanh` to the machine-specific libm wrapper sources.

## Important APIs/Data Structures
Important API surface: `_tanh`. Important compile-time/data elements include None visible in this file.; these are used with SPU vector types such as `vec_float4`, `vec_double2`, and mask vectors when present in the source.

## Control Flow
The header is an inline bridge: it prepares scalar values as vector lanes or evaluates the vector routine directly, then extracts or returns the computed lane result.

## Dependencies
Includes `headers/tanhd2.h`. Internal calls/macros observed: `_tanh`, `spu_extract`, `_tanhd2`, `spu_promote`.

## Integration Points
Included by the corresponding SPU `.c` wrapper or by sibling SPU headers, making the inline routine part of the machine libm implementation rather than a separately linked object.

## Risks
Risks concentrate around exact IEEE edge cases, lane mask polarity, and SPU-specific type conversions. Header-only implementation also means any include-order or macro-guard problem can break multiple wrappers at compile time.

## Test/Build Signals
Build signal is successful compilation with `__SPU__` and the included helper headers available. Runtime signals should compare scalar and vector lanes for zeros, infinities, NaNs, boundary exponents, and representative normal inputs.

## Source Notes
The listed source has 7 lines. Local includes: `headers/tanhd2.h`. Local exported/defined functions detected: `_tanh`.

