# Research: sources/llvm-project/mlir/lib/Conversion/TensorToLinalg/TensorToLinalgPass.cpp

## Purpose
This file implements the Tensor-to-Linalg conversion pass.

## Important APIs/data structures
The pass class is `ConvertTensorToLinalgPass`, derived from generated `ConvertTensorToLinalgPassBase`. It uses `ConversionTarget`, `RewritePatternSet`, and `populateTensorToLinalgPatterns`.

## Control Flow
`runOnOperation` marks Arith, Linalg, and Tensor dialects legal, marks `tensor::PadOp` illegal, populates tensor-to-linalg patterns, and applies partial conversion. Failure to eliminate illegal pad operations signals pass failure.

## Dependencies
The pass depends on TensorToLinalg APIs, Arith, Linalg, Tensor dialects, generated pass definitions, and dialect conversion infrastructure.

## Integration Points
This pass packages the narrow pad decomposition pattern set into a pipeline-ready conversion pass.

## Risks
Only `tensor.pad` is illegal; other Tensor dialect operations remain legal. If `DecomposePadOpPattern` cannot handle a pad form, partial conversion fails.

## Test/build signals
Pass tests should include supported and unsupported pad operations and verify resulting IR uses legal Arith/Linalg/Tensor constructs. Build requires generated pass declarations.
