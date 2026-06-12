# Research: sources/musl/src/math/lrint.c

## Purpose
- Implements musl's `lrint` support for round-to-long using current rounding mode.
- Source shape: `.c` file with 72 lines and 1735 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `__attribute__`, `lrint`.
- Important macros/constants visible in the file: `EPS`.
- Direct includes: `limits.h`, `fenv.h`, `math.h`, `libm.h`, `float.h`, `stdint.h`.

## Control flow
- The implementation inspects exponent/sign bits or uses target instructions to choose between already-integral, fractional, overflow, and zero-result cases.
- Detected flow features: conditional branches.
- Notable calls or callees in the body: `lrint_slow`, `fetestexcept`, `rint`, `feclearexcept`, `asuint64`, `asdouble`.

## Dependencies
- `limits.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `fenv.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `libm.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- `float.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `stdint.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- Body-level dependencies/calls detected: `lrint_slow`, `fetestexcept`, `rint`, `feclearexcept`, `asuint64`, `asdouble`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `__attribute__`, `lrint`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
