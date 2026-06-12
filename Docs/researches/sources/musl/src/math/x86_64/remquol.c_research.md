# Research: sources/musl/src/math/x86_64/remquol.c

## Purpose
- Implements the x86_64-specific musl entry point for long double IEEE remainder plus quotient bits.
- Source shape: `.c` file with 32 lines and 1150 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `remquol`.
- Direct includes: `math.h`.

## Control flow
- The implementation manipulates floating-point representation and handles boundary cases before returning the adjusted value or split result.
- Detected flow features: while-loops, inline assembly.
- Notable calls or callees in the body: `__asm__`.

## Dependencies
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- Body-level dependencies/calls detected: `__asm__`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- The `x86_64` path is selected only for that target architecture and must remain ABI-compatible with the generic symbol it replaces or supplements.
- Symbol-level integration centers on `remquol`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.
- Architecture-specific instruction choices may differ in exception behavior, register clobbers, or long-double format assumptions.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
- Architecture signal: assemble or compile for the named target and inspect that the selected object exports the expected symbol.
