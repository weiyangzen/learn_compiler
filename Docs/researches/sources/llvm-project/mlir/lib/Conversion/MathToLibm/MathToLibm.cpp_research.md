# Research: sources/llvm-project/mlir/lib/Conversion/MathToLibm/MathToLibm.cpp

## Purpose
This file lowers Math dialect operations to scalar `func.call` operations targeting libm-style functions, inserting private declarations as needed.

## Important APIs/data structures
`VecOpToScalarOp` linearizes vector math into scalar element operations. `PromoteOpToF32` extends f16/bf16 scalar ops to f32 and truncates the result back. `ScalarOpToLibmCall` creates or reuses a `func::FuncOp` declaration and replaces the math op with `func::CallOp`. `populateMathToLibmConversionPatterns` maps a large set of math ops to f32/f64 libm names.

## Control flow
For each supported operation, population installs vector scalarization, small-float promotion, and scalar call conversion. The pass marks Arith, Builtin, Func, and Vector legal and the entire Math dialect illegal, then applies partial conversion. Declarations are inserted at the start of the nearest symbol table and marked private with LLVM `readnone` to communicate pure math behavior to later LLVM-oriented pipelines.

## Dependencies
The file depends on Arith for extensions/truncations/constants, Func for declarations and calls, LLVM dialect for the `readnone` attribute name, Math for source ops, Vector and indexing utilities for scalarization, Builtin dialect, pattern matching, and dialect conversion.

## Integration points
The output integrates with Func-to-LLVM lowering and later native linking against libm. The public pattern population function allows other passes to reuse the libm conversion with custom benefits.

## Risks
The pass marks the full Math dialect illegal, so any unsupported Math op causes conversion failure. Vector scalarization can greatly expand IR. f16/bf16 promotion changes computation precision and may not match target-native half math. Libm names such as `roundeven`, `rsqrt`, and their suffixed variants are platform-sensitive and may not exist on all C libraries.

## Test/build signals
Tests should verify scalar f32/f64 function names, declaration reuse, vector expansion, f16/bf16 promotion, `readnone` attributes, and failure for unsupported math operations. Build success requires Func, Vector, Arith, Math, and LLVM dialect linkage.
