# Research: sources/musl/src/math/nearbyintf.c

## Purpose
- Implements musl's `nearbyintf` support for float round without raising inexact.
- Source shape: `.c` file with 18 lines and 250 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `nearbyintf`.
- Direct includes: `fenv.h`, `math.h`.

## Control flow
- The implementation inspects exponent/sign bits or uses target instructions to choose between already-integral, fractional, overflow, and zero-result cases.
- Detected flow features: conditional branches.
- Notable calls or callees in the body: `fetestexcept`, `rintf`, `feclearexcept`.

## Dependencies
- `fenv.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- Body-level dependencies/calls detected: `fetestexcept`, `rintf`, `feclearexcept`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `nearbyintf`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
