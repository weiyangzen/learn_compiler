# Research: sources/musl/src/math/scalblnl.c

## Purpose
- Implements musl's `scalblnl` support for scale long double by long exponent.
- Source shape: `.c` file with 19 lines and 332 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `scalblnl`.
- Direct includes: `limits.h`, `math.h`, `float.h`.

## Control flow
- The implementation manipulates floating-point representation and handles boundary cases before returning the adjusted value or split result.
- Detected flow features: conditional branches.
- Notable calls or callees in the body: `scalbln`, `scalbnl`.

## Dependencies
- `limits.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `float.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- Body-level dependencies/calls detected: `scalbln`, `scalbnl`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `scalblnl`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
