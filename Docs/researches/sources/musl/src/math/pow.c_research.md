# Research: sources/musl/src/math/pow.c

## Purpose
- Implements musl's `pow` support for double exponentiation.
- Source shape: `.c` file with 343 lines and 10817 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `top12`, `log_inline`, `specialcase`, `exp_inline`, `checkint`, `zeroinfnan`, `pow`.
- Important macros/constants visible in the file: `T`, `A`, `Ln2hi`, `Ln2lo`, `N`, `OFF`, `InvLn2N`, `NegLn2hiN`, `NegLn2loN`, `Shift`, `C2`, `C3`.
- Direct includes: `math.h`, `stdint.h`, `libm.h`, `exp_data.h`, `pow_data.h`.

## Control flow
- The implementation separates exceptional floating-point inputs from the fast approximation path, then evaluates range reduction and polynomial/table logic for normal inputs.
- Detected flow features: conditional branches, for-loops.
- Notable calls or callees in the body: `N`, `asuint64`, `asdouble`, `__builtin_fma`, `eval_as_double`, `fabs`, `fp_force_eval`, `fp_barrier`, `SIGN_BIAS`, `predict_false`, `__math_uflow`, `__math_oflow`, `roundtoint`, `converttoint`, `issignaling_inline`, `__math_invalid`.

## Dependencies
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `stdint.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `libm.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- `exp_data.h` declares the approximation tables or coefficient structures consumed by this file.
- `pow_data.h` declares the approximation tables or coefficient structures consumed by this file.
- Body-level dependencies/calls detected: `N`, `asuint64`, `asdouble`, `__builtin_fma`, `eval_as_double`, `fabs`, `fp_force_eval`, `fp_barrier`, `SIGN_BIAS`, `predict_false`, `__math_uflow`, `__math_oflow`, `roundtoint`, `converttoint`, `issignaling_inline`, `__math_invalid`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `top12`, `log_inline`, `specialcase`, `exp_inline`, `checkint`, `zeroinfnan`, `pow`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
