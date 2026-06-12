# Research: sources/llvm-project/mlir/examples/toy/Ch6/mlir/ToyCombine.td

## Purpose
Provides chapter 6 declarative rewrite rules for Toy reshape canonicalization. The file is consumed by MLIR TableGen to produce `ToyCombine.inc`, which `ToyCombine.cpp` registers with the canonicalizer.

## Important APIs/Data Structures
Defines three patterns: `ReshapeReshapeOptPattern`, `FoldConstantReshapeOptPattern`, and `RedundantReshapeOptPattern`. It also defines native helper `ReshapeConstant` and constraint `TypesAreIdentical`.

## Control Flow
There is no runtime control flow in the TableGen file. At build time, `mlir_tablegen(... -gen-rewriters)` expands these `Pat` definitions into C++ rewrite classes. At runtime, the canonicalizer applies them through `ReshapeOp::getCanonicalizationPatterns`.

## Dependencies
Depends on `mlir/IR/PatternBase.td` and `toy/Ops.td`. The native code call assumes the constant attribute supports `reshape` and that the result type is a `ShapedType`.

## Integration Points
Compiled by the Toy chapter CMake target and included from `ToyCombine.cpp`. It depends on the `ReshapeOp` and `ConstantOp` ODS definitions being available and stable.

## Risks
Inline native C++ in TableGen can break silently on API changes. The constant reshape pattern assumes the reshape target has a valid shaped type and that the element count is compatible.

## Test/Build Signals
Signals include TableGen generation failures, C++ compile failures in generated rewriters, and canonicalizer tests showing nested/identity/constant reshape patterns are or are not applied.
