# Research: sources/musl/src/math/sincosl.c

## Purpose
- Implements musl's `sincosl` support for compute long double sine and cosine together.
- Source shape: `.c` file with 60 lines and 1089 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `sincosl`.
- Important macros/constants visible in the file: `_GNU_SOURCE`.
- Direct includes: `libm.h`.

## Control flow
- The implementation separates exceptional floating-point inputs from the fast approximation path, then evaluates range reduction and polynomial/table logic for normal inputs.
- Detected flow features: conditional branches, switch dispatch.
- Notable calls or callees in the body: `sincos`, `elif`, `FORCE_EVAL`, `__sinl`, `__cosl`, `__rem_pio2l`.

## Dependencies
- `libm.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- Body-level dependencies/calls detected: `sincos`, `elif`, `FORCE_EVAL`, `__sinl`, `__cosl`, `__rem_pio2l`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `sincosl`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
