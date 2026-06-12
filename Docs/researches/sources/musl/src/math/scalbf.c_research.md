# Research: sources/musl/src/math/scalbf.c

## Purpose
- Implements musl's `scalbf` support for float legacy scale by floating exponent.
- Source shape: `.c` file with 32 lines and 887 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `scalbf`.
- Important macros/constants visible in the file: `_GNU_SOURCE`.
- Direct includes: `math.h`.

## Control flow
- The implementation manipulates floating-point representation and handles boundary cases before returning the adjusted value or split result.
- Detected flow features: conditional branches.
- Notable calls or callees in the body: `isnan`, `isfinite`, `rintf`, `scalbnf`.

## Dependencies
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- Body-level dependencies/calls detected: `isnan`, `isfinite`, `rintf`, `scalbnf`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `scalbf`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
