# Research: sources/musl/src/math/nexttowardl.c

## Purpose
- Implements musl's `nexttowardl` support for next representable long double toward a target.
- Source shape: `.c` file with 6 lines and 103 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `nexttowardl`.
- Direct includes: `math.h`.

## Control flow
- The implementation manipulates floating-point representation and handles boundary cases before returning the adjusted value or split result.
- Notable calls or callees in the body: `nextafterl`.

## Dependencies
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- Body-level dependencies/calls detected: `nextafterl`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `nexttowardl`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
