# Research: sources/llvm-project/mlir/test/Target/LLVMIR/Import/incorrect-scalable-vector-check.ll

## Purpose
This regression test ensures fixed-vector pointer shuffles are not incorrectly treated as scalable-vector cases during import.

## Important APIs/Data Structures
It defines `@shufflevector_crash` with a `<2 x ptr>` argument and a shufflevector pattern that previously risked crashing or taking the wrong scalable-vector branch.

## Control Flow
The function is straight-line vector manipulation. The important behavior is successful import rather than a rich output shape.

## Dependencies
It depends on `mlir-translate --import-llvm`, FileCheck, and vector type classification in the LLVM importer.

## Integration Points
Vector type import feeds instruction lowering for shuffles and other SIMD operations. Correct fixed/scalable detection is required before MLIR vector types can be built.

## Risks
A bad scalable-vector check can crash the importer or reject valid fixed-vector LLVM IR. Pointer element vectors are a specific edge case.

## Test/Build Signals
Passing FileCheck output confirms the function imports and the importer does not crash.
