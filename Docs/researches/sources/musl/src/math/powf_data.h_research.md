# Research: sources/musl/src/math/powf_data.h

## Purpose
- Declares table sizes, structures, and extern data used by the `powf` math approximation implementation.
- Source shape: `.h` file with 26 lines and 555 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- No C-level exported function definitions were detected; this file is primarily data, declarations, or assembly entry glue.
- Important macros/constants visible in the file: `_POWF_DATA_H`, `POWF_LOG2_TABLE_BITS`, `POWF_LOG2_POLY_ORDER`, `POWF_SCALE_BITS`, `POWF_SCALE`.
- Named structures referenced or defined: `struct powf_log2_data`.
- Direct includes: `libm.h`, `exp2f_data.h`.

## Control flow
- Control flow is intentionally absent or minimal; the file contributes constants, declarations, or tables consumed by neighboring implementation units.
- Detected flow features: conditional branches, hidden libc symbols.
- Notable calls or callees in the body: `POWF_SCALE`.

## Dependencies
- `libm.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- `exp2f_data.h` declares the approximation tables or coefficient structures consumed by this file.
- Body-level dependencies/calls detected: `POWF_SCALE`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Neighboring C files include this header to share table layouts and extern declarations; changing it affects all consumers compiled against the same private ABI.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.
- Table or coefficient edits can silently degrade ULP accuracy across the corresponding approximation routine.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
