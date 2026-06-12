# Research: sources/musl/src/math/sqrtl.c

## Purpose
- Implements musl's `sqrtl` support for long double square root.
- Source shape: `.c` file with 259 lines and 5498 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `sqrtl`, `mkldbl`, `asu128`, `mul32`, `mul64`, `add64`, `add128`, `sub64`, `sub128`, `lsh`, `rsh`, `mul64_128`, `mul128`, `mul128_tail`.
- Important macros/constants visible in the file: `FENV_SUPPORT`.
- Direct includes: `stdint.h`, `math.h`, `float.h`, `libm.h`, `sqrt_data.h`.

## Control flow
- The implementation separates exceptional floating-point inputs from the fast approximation path, then evaluates range reduction and polynomial/table logic for normal inputs.
- Detected flow features: conditional branches, for-loops, switch dispatch.
- Notable calls or callees in the body: `sqrt`, `elif`, `predict_false`, `__math_invalidl`.

## Dependencies
- `stdint.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `float.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `libm.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- `sqrt_data.h` declares the approximation tables or coefficient structures consumed by this file.
- Body-level dependencies/calls detected: `sqrt`, `elif`, `predict_false`, `__math_invalidl`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `sqrtl`, `mkldbl`, `asu128`, `mul32`, `mul64`, `add64`, `add128`, `sub64`, `sub128`, `lsh`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
