# Research: sources/musl/src/math/nearbyintl.c

## Purpose
- Implements musl's `nearbyintl` support for long double round without raising inexact.
- Source shape: `.c` file with 26 lines and 406 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `nearbyintl`.
- Direct includes: `math.h`, `float.h`, `fenv.h`.

## Control flow
- The implementation inspects exponent/sign bits or uses target instructions to choose between already-integral, fractional, overflow, and zero-result cases.
- Detected flow features: conditional branches.
- Notable calls or callees in the body: `nearbyint`, `fetestexcept`, `rintl`, `feclearexcept`.

## Dependencies
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `float.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `fenv.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- Body-level dependencies/calls detected: `nearbyint`, `fetestexcept`, `rintl`, `feclearexcept`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `nearbyintl`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
