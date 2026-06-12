# Research: sources/llvm-project/mlir/examples/toy/Ch7/mlir/ToyCombine.td

## Purpose
Defines chapter 7 declarative rewrite rules for Toy reshape canonicalization. It is equivalent in role to the Ch6 file and is generated into `ToyCombine.inc`.

## Important APIs/Data Structures
Defines `ReshapeReshapeOptPattern`, native code helper `ReshapeConstant`, `FoldConstantReshapeOptPattern`, constraint `TypesAreIdentical`, and `RedundantReshapeOptPattern`.

## Control Flow
The file is evaluated by TableGen at build time. Generated rewrite patterns are registered by `ToyCombine.cpp` and executed by MLIR canonicalizer passes at runtime.

## Dependencies
Depends on `mlir/IR/PatternBase.td` and Ch7 `toy/Ops.td`. The native reshape code assumes `ShapedType` and constant attribute support.

## Integration Points
Configured in `Ch7/CMakeLists.txt` via `mlir_tablegen(ToyCombine.inc -gen-rewriters)`. Runtime registration is in `ReshapeOp::getCanonicalizationPatterns`.

## Risks
No Ch7 struct-specific DRR patterns are defined here; struct canonicalization is handled in C++ folding. ODS name changes or builder changes can break generated code.

## Test/Build Signals
Signals are TableGen generation success, compile success of generated patterns, and canonicalizer tests for nested, constant, and redundant reshapes.
