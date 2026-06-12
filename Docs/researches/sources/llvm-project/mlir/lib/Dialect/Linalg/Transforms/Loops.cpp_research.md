# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/Loops.cpp

## Purpose
This file lowers Linalg operations with pure buffer semantics to explicit loop nests. It supports lowering to `affine.for`, `scf.for`, and `scf.parallel`, emitting scalar loads, cloned payload computation, and stores to output buffers.

## Important APIs/data structures
Public APIs are `mlir::linalg::linalgOpToAffineLoops`, `mlir::linalg::linalgOpToLoops`, and `mlir::linalg::linalgOpToParallelLoops`, each returning `FailureOr<LinalgLoops>`. Passes are `LowerToAffineLoops`, `LowerToLoops`, and `LowerToParallelLoops`.

Important helpers include `makeCanonicalAffineApplies`, `inlineRegionAndEmitStore`, `emitScalarImplementation`, `replaceIndexOpsByInductionVariables`, `linalgOpToLoopsImpl`, and local `FoldAffineOp`. `LinalgRewritePattern<LoopType>` adapts the lowering to greedy rewrite infrastructure.

## Control Flow
Lowering requires pure buffer semantics. It asks the Linalg op for loop ranges and iterator types, then delegates loop construction to `GenerateLoopNest<LoopTy>::doit`. In the innermost body, it computes indexed input/output values using affine applies from the operation's indexing maps. It loads scalar input and output elements, clones the original region body with block arguments mapped to those scalars, and stores yielded values into output buffers. After loop generation, it gathers loop operations from induction variables and replaces `linalg.index` ops in the generated loop body with the corresponding induction variables. The original Linalg op is erased by the rewrite pattern.

## Dependencies
The file depends on Linalg passes, affine, arith, func, Linalg IR/transforms/utils, SCF transforms and affine canonicalization utilities, affine maps, IR mapping, dialect conversion and fold utilities, greedy rewrite driver, and LLVM type switching.

## Integration Points
This is a classic lowering stage from structured Linalg-on-buffers to loop-level IR. The pass variants register needed memref and SCF dialects and also add dim and affine canonicalization patterns to clean generated indexing expressions.

## Risks
Tensor semantics are not supported. The region inlining path assumes a single block with a terminator that yields output values. Pooling helper code is present but narrowly scoped. The generated loops must match the number of induction variables expected by the Linalg op; failures here cause lowering failure or assertions.

## Test/build signals
Tests should cover generic and named Linalg buffer ops lowered to affine, SCF for, and SCF parallel loops; scalar operands; non-identity indexing maps; output loads for reductions; and `linalg.index` replacement. Negative tests should include tensor semantics and malformed regions.
