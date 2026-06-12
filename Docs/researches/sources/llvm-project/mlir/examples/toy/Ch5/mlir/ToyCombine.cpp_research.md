# Research: sources/llvm-project/mlir/examples/toy/Ch5/mlir/ToyCombine.cpp

## Purpose
Registers Chapter 5 Toy canonicalization patterns for transpose and reshape simplification.

## Important APIs/data structures
Includes generated `ToyCombine.inc`, defines `SimplifyRedundantTranspose`, and implements `TransposeOp::getCanonicalizationPatterns` plus `ReshapeOp::getCanonicalizationPatterns`.

## Control flow
Canonicalization checks for nested transpose operations and replaces `transpose(transpose(x))` with `x`. Reshape patterns are generated from TableGen and registered for nested reshape collapse, constant reshape folding, and no-op reshape replacement.

## Dependencies
Depends on MLIR rewrite pattern infrastructure, Toy dialect declarations, and generated rewriter code.

## Integration points
Runs when `toyc.cpp` adds `createCanonicalizerPass()`, including before affine lowering. It reduces the amount of Toy IR the lowering pass must handle.

## Risks
Generated and handwritten patterns must stay consistent with Toy op semantics. Constant reshape folding relies on compatible element counts and result shaped types.

## Test/build signals
Build requires `ToyCh5CombineIncGen`. Runtime signals are optimized MLIR where redundant reshapes and nested transposes disappear under `toyc-ch5 -emit=mlir -opt`.
