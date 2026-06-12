# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/Transforms/ConcatOpPatterns.cpp

## Purpose

This file provides the rewrite pattern that decomposes `tensor.concat` into a destination tensor plus a chain of `tensor.insert_slice` operations.

## Important APIs/data structures

- `DecomposeTensorConcatOp` is an `OpRewritePattern<ConcatOp>`.
- It calls `ConcatOp::decomposeOperation` to produce the lowered replacement values.
- `populateDecomposeTensorConcatPatterns` adds the pattern to a `RewritePatternSet`.

## Control flow

The pattern matches a `tensor.concat`, delegates decomposition to the op method, reports a match failure if decomposition fails, and replaces the concat with the first decomposed value. The resulting IR is expected to be a `tensor.empty` of the concat result shape followed by sequential `tensor.insert_slice` ops at accumulated offsets along the concat dimension.

## Dependencies

The file depends on Tensor IR, Tensor transform declarations, and MLIR pattern-rewrite infrastructure. Most shape and insertion logic is intentionally delegated to `ConcatOp::decomposeOperation` in `TensorOps.cpp`.

## Integration points

- `populateDecomposeTensorConcatPatterns` is called by Tensor transform ops and other passes that request concat decomposition.
- The decomposition creates canonical Tensor slice ops that can later be bufferized or optimized by insert-slice patterns.
- It shares concat verification and mixed-shape calculations with the core op implementation.

## Risks

- The pattern assumes `ConcatOp::decomposeOperation` returns a single replacement value.
- Dynamic concat dimensions depend on correct accumulated offset calculation in the op method.
- Decomposition may introduce more IR and delay optimal lowering if later insert-slice folding or bufferization does not run.

## Test/build signals

Build signal is successful compilation into `MLIRTensorTransforms`. Test signals should verify static and dynamic concat decomposition, correct offsets along the concat dimension, preservation of result type through casts when needed, and graceful match failure for unsupported decomposition.
