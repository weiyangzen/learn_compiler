# Research: sources/llvm-project/mlir/lib/Conversion/ComplexToStandard/ComplexToStandard.cpp

## Purpose
Expands many Complex dialect math operations into combinations of Arith, Math, and primitive Complex operations (`create`, `re`, `im`) without directly targeting LLVM or library calls.

## Important APIs/data structures
Important helpers include `computeAbs`, `evaluatePolynomial`, and `powOpConversionImpl`. Pattern classes cover abs, angle, atan2, equality/inequality, add/sub, div, exp, expm1, log/log1p, mul, neg, sign, sin/cos, sqrt/rsqrt, tan/tanh, conjugate, pow, and powi. `populateComplexToStandardConversionPatterns` is the exported pattern registration API.

## Control Flow
Most patterns extract real and imaginary components, compute scalar formulas with Arith/Math operations, and rebuild a complex value. Division delegates to shared algebraic or improved range-reduction helpers based on `complexRange`. Several patterns include special-case control through `arith.select` for zero, infinity, NaN, overflow, and branch-cut semantics. The pass marks Arith and Math legal, keeps primitive Complex create/re/im legal, adds patterns, and applies partial conversion.

## Dependencies
Depends on Complex, Arith, Math, dialect conversion, and ComplexCommon division helpers.

## Integration Points
This pass is often an early complex expansion stage before target-specific lowering. It leaves primitive complex representation operations for later conversion to LLVM, SPIR-V, or other dialects.

## Risks
The formulas are numerically sensitive, especially for abs/sqrt/rsqrt/division/pow and special values. Fast-math flags may suppress required NaN/Inf behavior if propagated incorrectly. Keeping primitive Complex ops legal means the pass may succeed without fully eliminating the dialect.

## Test/build signals
Tests should cover each registered op, f32/f64 behavior, fast-math propagation, division range options, branch-cut cases for pow/log/sqrt, zero and signed-zero behavior, NaN/Inf cases, and composition with later primitive Complex lowering.
