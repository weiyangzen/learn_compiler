# Research: sources/llvm-project/mlir/lib/Conversion/MathToFuncs/MathToFuncs.cpp

## Purpose
This file converts selected Math dialect operations into calls to generated local functions. It provides software implementations for integer power, floating power with integer exponent, and count-leading-zeros, including scalarization of vector forms where needed.

## Important APIs/data structures
The key patterns are `VecOpToScalarOp`, `IPowIOpLowering`, `FPowIOpLowering`, and `CtlzOpLowering`. Helper generators `createElementIPowIFunc`, `createElementFPowIFunc`, and `createCtlzFunc` emit private `func::FuncOp` bodies with `llvm.linkage = linkonce_odr`. `ConvertMathToFuncsPass` owns a `DenseMap<std::pair<OperationName, Type>, func::FuncOp>` that caches generated implementations.

## Control flow
The pass first walks the module in `generateOpImplementations`, detects convertible ops, and creates one helper function per operation/type pair. It then installs vector-to-scalar rewrites and scalar-to-call rewrites. `IPowI` uses exponentiation by squaring and special handling for negative integer exponents. `FPowI` normalizes negative/minimum exponents, computes by squaring, and optionally reciprocates. `ctlz` uses an `scf.if` and `scf.for` loop that shifts until the sign bit is set or returns bit width for zero. Partial conversion legalizes generated arith, cf, func, scf, and vector IR while keeping unsupported math ops legal dynamically.

## Dependencies
The file depends on Arith, ControlFlow, Func, LLVM dialect linkage attributes, Math, SCF, vector ops/utils, indexing utilities for vector linearization, type utilities, pass infrastructure, dialect conversion, `DenseMap`, `TypeSwitch`, and debug logging.

## Integration points
The generated pass definition `ConvertMathToFuncs` exposes this as a module-level conversion pass. The helper functions are inserted into the same module as the original math ops and are private/linkonce_odr, enabling later Func-to-LLVM or inlining pipelines to process them. The pass options `convertCtlz` and `minWidthOfFPowIExponent` control which operations are considered illegal and rewritten.

## Risks
Generated control-flow bodies are intricate and sensitive to integer signedness and edge cases such as minimum negative exponents. Vector scalarization expands every lane, which can create large IR for large vectors. The pass only pre-generates functions for operations seen before rewriting, so callbacks fail if new matching ops are introduced later in the same application. `isConvertible` looks at result element type for integer convertibility, which is suitable for IPowI/ctlz but not a general Math predicate.

## Test/build signals
Tests should cover scalar and vector IPowI, FPowI thresholds, ctlz enabled/disabled, one helper per type, linkonce/private attributes, negative exponent edge cases, zero inputs, and dynamic legality leaving unsupported ops intact. Build signals require all intermediate dialect dependencies and generated pass definitions.
