# Research: sources/llvm-project/mlir/examples/toy/Ch4/mlir/ToyCombine.td

## Purpose
Defines declarative rewrite rules for Toy canonicalization using MLIR TableGen DRR. These rules are compiled into `ToyCombine.inc` and registered from `ToyCombine.cpp`.

## Important APIs/data structures
Important records are `ReshapeReshapeOptPattern`, `ReshapeConstant`, `FoldConstantReshapeOptPattern`, `TypesAreIdentical`, and `RedundantReshapeOptPattern`. They operate on `ReshapeOp` and `ConstantOp` from `toy/Ops.td`.

## Control flow
At build time, `mlir_tablegen(... -gen-rewriters)` generates C++ rewrite pattern classes. At runtime, the canonicalizer applies them through `ReshapeOp::getCanonicalizationPatterns`: nested reshapes collapse, reshape of a constant folds into a reshaped constant attribute, and reshape with identical input/result types is replaced by its operand.

## Dependencies
Depends on `mlir/IR/PatternBase.td` and Toy op definitions. The native code call uses `DenseElementsAttr::reshape` and casts the result type to `ShapedType`.

## Integration points
Included by Ch4's build target and by `ToyCombine.cpp`. Its patterns run in the optimization pipeline after shape inference.

## Risks
Native code calls can become brittle if MLIR attribute APIs change. The constant reshape fold assumes compatible element counts and shaped result types. Type equality for redundant reshape is strict and will not remove semantically equivalent but textually different types.

## Test/build signals
Signals include successful generation of `ToyCombine.inc`, compilation of `ToyCombine.cpp`, and canonicalization tests showing reshape simplification in `toyc-ch4 -emit=mlir -opt`.
