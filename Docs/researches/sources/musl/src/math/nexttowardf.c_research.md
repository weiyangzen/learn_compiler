# Research: sources/musl/src/math/nexttowardf.c

## Purpose
- Implements musl's `nexttowardf` support for next representable float toward long double target.
- Source shape: `.c` file with 35 lines and 616 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `nexttowardf`.
- Direct includes: `libm.h`.

## Control flow
- The implementation manipulates floating-point representation and handles boundary cases before returning the adjusted value or split result.
- Detected flow features: conditional branches.
- Notable calls or callees in the body: `isnan`, `signbit`, `FORCE_EVAL`.

## Dependencies
- `libm.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- Body-level dependencies/calls detected: `isnan`, `signbit`, `FORCE_EVAL`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `nexttowardf`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
