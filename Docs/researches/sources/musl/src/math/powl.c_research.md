# Research: sources/musl/src/math/powl.c

## Purpose
- Implements musl's `powl` support for long double exponentiation.
- Source shape: `.c` file with 522 lines and 12481 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `powl`, `reducl`, `powil`.
- Top-level data/declarations: `huge`, `twom10000`.
- Important macros/constants visible in the file: `NXT`, `MEXP`, `MNEXP`, `LOG2EA`, `F`, `Fa`, `Fb`, `G`, `Ga`, `Gb`, `H`, `Ha`.
- Direct includes: `libm.h`.

## Control flow
- The implementation separates exceptional floating-point inputs from the fast approximation path, then evaluates range reduction and polynomial/table logic for normal inputs.
- Detected flow features: conditional branches, for-loops, while-loops.
- Notable calls or callees in the body: `pow`, `MEXP`, `MNEXP`, `isnan`, `fabsl`, `floorl`, `signbit`, `frexpl`, `__polevll`, `__p1evll`, `scalbnl`.

## Dependencies
- `libm.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- Body-level dependencies/calls detected: `pow`, `MEXP`, `MNEXP`, `isnan`, `fabsl`, `floorl`, `signbit`, `frexpl`, `__polevll`, `__p1evll`, `scalbnl`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `powl`, `reducl`, `powil`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
