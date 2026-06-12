# Research: sources/musl/src/math/sincosf.c

## Purpose
- Implements musl's `sincosf` support for compute float sine and cosine together.
- Source shape: `.c` file with 117 lines and 2565 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `sincosf`.
- Top-level data/declarations: `s1pio2`, `s2pio2`, `s3pio2`, `s4pio2`.
- Important macros/constants visible in the file: `_GNU_SOURCE`.
- Direct includes: `libm.h`.

## Control flow
- The implementation separates exceptional floating-point inputs from the fast approximation path, then evaluates range reduction and polynomial/table logic for normal inputs.
- Detected flow features: conditional branches, switch dispatch.
- Notable calls or callees in the body: `GET_FLOAT_WORD`, `FORCE_EVAL`, `__sindf`, `__cosdf`, `__rem_pio2f`.

## Dependencies
- `libm.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- Body-level dependencies/calls detected: `GET_FLOAT_WORD`, `FORCE_EVAL`, `__sindf`, `__cosdf`, `__rem_pio2f`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `sincosf`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
