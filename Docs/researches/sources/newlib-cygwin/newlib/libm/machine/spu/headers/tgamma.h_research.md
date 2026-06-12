# Research: sources/newlib-cygwin/newlib/libm/machine/spu/headers/tgamma.h

## Purpose
Provides the SPU inline implementation layer for gamma function, exposing `_tgamma` to the machine-specific libm wrapper sources.

## Important APIs/Data Structures
Important API surface: `_tgamma`. Important compile-time/data elements include `_IEEE_LIBM`; these are used with SPU vector types such as `vec_float4`, `vec_double2`, and mask vectors when present in the source.

## Control Flow
The scalar helper promotes the input to an SPU vector gamma routine, extracts the result lane, and maps domain/pole conditions to the scalar libm contract including `errno` behavior visible in the source.

## Dependencies
Includes `errno.h`, `headers/truncd2.h`, `headers/tgammad2.h`. Internal calls/macros observed: `_tgamma`, `spu_promote`, `spu_extract`, `_tgammad2`, `_truncd2`, `spu_cmpeq`, `spu_splats`, `spu_sel`, `spu_cmpgt`.

## Integration Points
Included by the corresponding SPU `.c` wrapper or by sibling SPU headers, making the inline routine part of the machine libm implementation rather than a separately linked object.

## Risks
Risks concentrate around exact IEEE edge cases, lane mask polarity, and SPU-specific type conversions. Header-only implementation also means any include-order or macro-guard problem can break multiple wrappers at compile time.

## Test/Build Signals
Build signal is successful compilation with `__SPU__` and the included helper headers available. Runtime signals should compare scalar and vector lanes for zeros, infinities, NaNs, boundary exponents, and representative normal inputs.

## Source Notes
The listed source has 31 lines. Local includes: `errno.h`, `headers/truncd2.h`, `headers/tgammad2.h`. Local exported/defined functions detected: `_tgamma`.

