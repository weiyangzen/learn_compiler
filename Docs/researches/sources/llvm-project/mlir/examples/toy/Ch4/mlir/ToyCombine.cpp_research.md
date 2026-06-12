# Research: sources/llvm-project/mlir/examples/toy/Ch4/mlir/ToyCombine.cpp

## Purpose
Registers Toy dialect canonicalization patterns used by MLIR's canonicalizer. It combines generated DRR reshape patterns with one handwritten transpose simplification.

## Important APIs/data structures
The file includes generated `ToyCombine.inc` patterns and defines `SimplifyRedundantTranspose`, an `OpRewritePattern<TransposeOp>`. It implements `TransposeOp::getCanonicalizationPatterns` and `ReshapeOp::getCanonicalizationPatterns`.

## Control flow
The handwritten pattern matches every `toy.transpose`, checks whether its operand is also defined by a `toy.transpose`, and replaces the outer transpose with the inner input. Reshape canonicalization registers TableGen-generated patterns for reshape-of-reshape, reshape-of-constant, and redundant same-type reshape.

## Dependencies
Depends on MLIR pattern matching infrastructure, `MLIRContext`, `Value`, Toy dialect op declarations, and generated rewrite code from `ToyCombine.td`.

## Integration points
Used when `toyc.cpp` adds the canonicalizer pass after shape inference. These patterns also support later lowering by removing unnecessary reshape/transpose ops before conversion.

## Risks
The transpose simplification assumes semantic equivalence for nested transposes, which is valid for simple reversal but depends on op verification preserving shape consistency. Generated reshape folding depends on constant attribute reshaping and type equality constraints.

## Test/build signals
Build requires `ToyCombine.inc` from TableGen. Test with `toyc-ch4 -emit=mlir -opt` and input containing nested transposes, nested reshapes, constant reshapes, and no-op reshapes.
