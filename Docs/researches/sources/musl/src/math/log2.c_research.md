# Research: sources/musl/src/math/log2.c

## Purpose
- Implements musl's `log2` support for double base-2 logarithm.
- Source shape: `.c` file with 122 lines and 3446 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `top16`, `log2`.
- Important macros/constants visible in the file: `T`, `T2`, `B`, `A`, `InvLn2hi`, `InvLn2lo`, `N`, `OFF`, `LO`, `HI`.
- Direct includes: `math.h`, `stdint.h`, `libm.h`, `log2_data.h`.

## Control flow
- The implementation separates exceptional floating-point inputs from the fast approximation path, then evaluates range reduction and polynomial/table logic for normal inputs.
- Detected flow features: conditional branches.
- Notable calls or callees in the body: `N`, `asuint64`, `predict_false`, `__builtin_fma`, `asdouble`, `eval_as_double`, `__math_divzero`, `__math_invalid`.

## Dependencies
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `stdint.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `libm.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- `log2_data.h` declares the approximation tables or coefficient structures consumed by this file.
- Body-level dependencies/calls detected: `N`, `asuint64`, `predict_false`, `__builtin_fma`, `asdouble`, `eval_as_double`, `__math_divzero`, `__math_invalid`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `top16`, `log2`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
