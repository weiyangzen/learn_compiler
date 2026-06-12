# Research: sources/musl/src/math/tgamma.c

## Purpose
- Implements musl's `tgamma` support for double gamma function.
- Source shape: `.c` file with 222 lines and 5464 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `sinpi`, `S`, `tgamma`, `__lgamma_r`, `lgamma_r`.
- Top-level data/declarations: `pi`, `gmhalf`, `Snum`, `Sden`, `fact`.
- Important macros/constants visible in the file: `N`.
- Direct includes: `libm.h`.

## Control flow
- The implementation separates exceptional floating-point inputs from the fast approximation path, then evaluates range reduction and polynomial/table logic for normal inputs.
- Detected flow features: conditional branches, for-loops, switch dispatch, weak aliases.
- Notable calls or callees in the body: `floor`, `__sin`, `__cos`, `FORCE_EVAL`, `exp`, `pow`, `isfinite`, `fabs`, `signbit`, `log`.

## Dependencies
- `libm.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- Body-level dependencies/calls detected: `floor`, `__sin`, `__cos`, `FORCE_EVAL`, `exp`, `pow`, `isfinite`, `fabs`, `signbit`, `log`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Weak aliases expose compatibility names without duplicating implementation bodies.
- Symbol-level integration centers on `sinpi`, `S`, `tgamma`, `__lgamma_r`, `lgamma_r`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
