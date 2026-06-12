# Research: sources/musl/src/math/powf.c

## Purpose
- Implements musl's `powf` support for float exponentiation.
- Source shape: `.c` file with 185 lines and 5022 bytes, reviewed only within the requested subset.

## Important APIs/data structures
- Primary symbols: `log2_inline`, `exp2_inline`, `checkint`, `zeroinfnan`, `powf`.
- Important macros/constants visible in the file: `N`, `T`, `A`, `OFF`, `SIGN_BIAS`, `C`, `SHIFT`.
- Direct includes: `math.h`, `stdint.h`, `libm.h`, `exp2f_data.h`, `powf_data.h`.

## Control flow
- The implementation separates exceptional floating-point inputs from the fast approximation path, then evaluates range reduction and polynomial/table logic for normal inputs.
- Detected flow features: conditional branches.
- Notable calls or callees in the body: `N`, `asfloat`, `SIGN_BIAS`, `roundtoint`, `converttoint`, `eval_as_double`, `asuint64`, `asdouble`, `eval_as_float`, `asuint`, `predict_false`, `issignalingf_inline`, `fp_barrierf`, `__math_invalidf`, `__math_oflowf`, `__math_uflowf`.

## Dependencies
- `math.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `stdint.h` supplies standard numeric types, limits, floating-point environment, or libm declarations.
- `libm.h` is a musl-internal header used for ABI glue, helper macros, or low-level libc integration.
- `exp2f_data.h` declares the approximation tables or coefficient structures consumed by this file.
- `powf_data.h` declares the approximation tables or coefficient structures consumed by this file.
- Body-level dependencies/calls detected: `N`, `asfloat`, `SIGN_BIAS`, `roundtoint`, `converttoint`, `eval_as_double`, `asuint64`, `asdouble`, `eval_as_float`, `asuint`, `predict_false`, `issignalingf_inline`, `fp_barrierf`, `__math_invalidf`, `__math_oflowf`, `__math_uflowf`.

## Integration points
- Integrated through libm's public math symbols and musl's internal floating-point helper macros, with architecture directories overriding generic routines where selected by the build.
- Symbol-level integration centers on `log2_inline`, `exp2_inline`, `checkint`, `zeroinfnan`, `powf`.

## Risks
- Floating-point edge cases are high risk: NaN payloads, signed zero, infinities, subnormals, rounding modes, and exception flags can all be observable.

## Test/build signals
- Build signal: compile this file as part of the musl source tree for the intended target architecture and verify no missing private headers or duplicate symbols.
- Runtime signal: compare results against libm conformance vectors covering normal values, special values, subnormals, signed zero, overflow/underflow, and active rounding modes.
