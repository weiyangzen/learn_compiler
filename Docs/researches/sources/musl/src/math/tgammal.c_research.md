# Research: sources/musl/src/math/tgammal.c

## Purpose
- Implements musl's `tgammal` support for long double gamma function.
- Source shape: `.c` file with 281 lines and 6608 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `tgammal`, `stirf`.
- Important macros/constants visible in the file: `MAXGAML`, `MAXSTIR`.
- Direct includes: `libm.h`.

## Control flow
- The implementation separates exceptional floating-point inputs from the fast approximation path, then evaluates range reduction and polynomial/table logic for normal inputs.
- Detected flow features: conditional branches, for-loops, while-loops, goto-based error or loop exits.
- Notable calls or callees in the body: `tgamma`, `__polevll`, `expl`, `powl`, `isfinite`, `fabsl`, `floorl`, `sinl`.

## Dependencies
- `libm.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- Body-level dependencies/calls detected: `tgamma`, `__polevll`, `expl`, `powl`, `isfinite`, `fabsl`, `floorl`, `sinl`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `tgammal`, `stirf`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
