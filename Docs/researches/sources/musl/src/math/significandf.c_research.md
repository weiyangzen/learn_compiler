# Research: sources/musl/src/math/significandf.c

## Purpose
- Implements musl's `significandf` support for return normalized float significand.
- Source shape: `.c` file with 7 lines and 103 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `significandf`.
- Important macros/constants visible in the file: `_GNU_SOURCE`.
- Direct includes: `math.h`.

## Control flow
- The function is a compact libm entry point with special-case handling around the core arithmetic operation.
- Notable calls or callees in the body: `scalbnf`, `ilogbf`.

## Dependencies
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- Body-level dependencies/calls detected: `scalbnf`, `ilogbf`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `significandf`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
