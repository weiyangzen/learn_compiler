# Research: sources/llvm-project/mlir/lib/Conversion/MathToEmitC/MathToEmitC.cpp

## Purpose
This file provides rewrite patterns that replace selected floating-point Math dialect operations with `emitc.call_opaque` calls to C or C++ math functions.

## Important APIs/data structures
`LowerToEmitCCallOpaque<OpType>` is the reusable `OpRewritePattern`. It stores the base callee string and `emitc::LanguageTarget`. The public `populateConvertMathToEmitCPatterns` function registers lowerings for floor, round, roundeven, exp, cos, sin, acos, asin, atan2, ceil, fabs, pow, and sqrt.

## Control flow
The pattern first validates that all operands and results are f32 or f64. It then adjusts the callee spelling: C++11 gets `std::` qualification, while C99 appends `f` for f32 operands. Finally it replaces the original math op with `emitc::CallOpaqueOp` preserving result type and operands.

## Dependencies
The implementation depends on the EmitC dialect for call opaque ops and language target selection, the Math dialect for source operation types, and dialect conversion pattern infrastructure.

## Integration points
`populateConvertMathToEmitCPatterns` is consumed by `MathToEmitCPass.cpp` and can also be used by custom conversion pipelines. The generated EmitC calls integrate with later EmitC translation, where the callee strings must match available C/C++ standard math APIs.

## Risks
Only scalar f32/f64-like signatures are accepted; vectors, integer math, f16/bf16, and multi-result operations are not handled. `roundeven` naming differs between standards and library availability, so target C library support matters. The pattern file registers `math::RoundEvenOp`, but the pass file's illegal-op list does not include it, which can leave `roundeven` untouched in pass-driven conversion.

## Test/build signals
Tests should verify C99 f32 suffixing, C++ `std::` qualification, f64 unsuffixed names, rejection of unsupported types, and consistency between populated patterns and the pass legality set. Build signals are successful inclusion of EmitC and Math dialect headers.
