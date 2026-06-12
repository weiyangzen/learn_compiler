# Research: sources/musl/src/math/s390x/nearbyintl.c

## Purpose
- Implements the s390x-specific musl entry point for long double round without raising inexact.
- Source shape: `.c` file with 15 lines and 207 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `nearbyintl`.
- Direct includes: `math.h`, `../nearbyintl.c`.

## Control flow
- The implementation inspects exponent/sign bits or uses target instructions to choose between already-integral, fractional, overflow, and zero-result cases.
- Detected flow features: conditional branches.
- Notable calls or callees in the body: `__asm__`.

## Dependencies
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `../nearbyintl.c` is included directly by this source.
- Body-level dependencies/calls detected: `__asm__`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- The `s390x` path is selected only for that target architecture and must remain ABI-compatible with the generic symbol it replaces or supplements.
- Symbol-level integration centers on `nearbyintl`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.
- Architecture-specific instruction choices may differ in exception behavior, register clobbers, or long-double format assumptions.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
- Architecture signal: assemble or compile for the named target and inspect that the selected object exports the expected symbol.
