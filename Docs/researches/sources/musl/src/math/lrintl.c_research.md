# Research: sources/musl/src/math/lrintl.c

## Purpose
- Implements musl's `lrintl` support for long double round-to-long using current rounding mode.
- Source shape: `.c` file with 36 lines and 672 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `lrintl`.
- Direct includes: `limits.h`, `fenv.h`, `libm.h`.

## Control flow
- The implementation inspects exponent/sign bits or uses target instructions to choose between already-integral, fractional, overflow, and zero-result cases.
- Detected flow features: conditional branches.
- Notable calls or callees in the body: `lrint`, `fetestexcept`, `rintl`, `feclearexcept`.

## Dependencies
- `limits.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `fenv.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `libm.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- Body-level dependencies/calls detected: `lrint`, `fetestexcept`, `rintl`, `feclearexcept`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `lrintl`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
