# Research: sources/llvm-project/mlir/examples/toy/Ch5/mlir/ToyCombine.td

## Purpose
Specifies Chapter 5 declarative Toy rewrite rules for MLIR canonicalization.

## Important APIs/data structures
Important DRR records are `ReshapeReshapeOptPattern`, `ReshapeConstant`, `FoldConstantReshapeOptPattern`, `TypesAreIdentical`, and `RedundantReshapeOptPattern`.

## Control flow
TableGen converts these patterns into C++ rewrite classes. At runtime, `ToyCombine.cpp` registers them on `ReshapeOp`, and MLIR's canonicalizer applies them greedily.

## Dependencies
Depends on `mlir/IR/PatternBase.td` and local `toy/Ops.td`. The native code call uses constant attribute reshape support.

## Integration points
Generated as `ToyCombine.inc` by `Ch5/CMakeLists.txt`. The patterns support both optimized Toy MLIR output and pre-cleanup for affine lowering.

## Risks
The native code snippet is tied to MLIR C++ APIs. Strict type equality for redundant reshape may miss equivalent forms. Invalid reshape sizes would surface through attribute/type verification.

## Test/build signals
Signals include successful generation of `ToyCombine.inc` and canonicalization output from `toyc-ch5 -emit=mlir -opt`.
