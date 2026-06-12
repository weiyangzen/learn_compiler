# Research: sources/musl/src/math/logbl.c

## Purpose
- Implements musl's `logbl` support for long double exponent extraction.
- Source shape: `.c` file with 16 lines and 256 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `logbl`.
- Direct includes: `math.h`.

## Control flow
- The implementation separates exceptional floating-point inputs from the fast approximation path, then evaluates range reduction and polynomial/table logic for normal inputs.
- Detected flow features: conditional branches.
- Notable calls or callees in the body: `logb`, `isfinite`, `ilogbl`.

## Dependencies
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- Body-level dependencies/calls detected: `logb`, `isfinite`, `ilogbl`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `logbl`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
