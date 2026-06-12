# Research: sources/llvm-project/mlir/examples/toy/Ch3/mlir/ToyCombine.td

## Purpose
Defines Ch3 declarative rewrite rules for Toy reshape optimizations using MLIR's DRR TableGen framework.

## Important APIs/Data Structures
- Includes `mlir/IR/PatternBase.td` and `toy/Ops.td`.
- `ReshapeReshapeOptPattern` rewrites `ReshapeOp(ReshapeOp $arg)` to `ReshapeOp $arg`.
- `ReshapeConstant` uses `NativeCodeCall` to reshape a dense constant attribute to the result shaped type.
- `FoldConstantReshapeOptPattern` rewrites reshape of a constant into a new constant.
- `TypesAreIdentical` constrains redundant reshape removal when input and output types match.
- `RedundantReshapeOptPattern` replaces such reshapes with the original value.

## Control Flow
At build time, TableGen generates C++ pattern classes into `ToyCombine.inc`. At runtime, `ToyCombine.cpp` registers those generated classes with `ReshapeOp` canonicalization patterns, and MLIR's canonicalizer applies them greedily where matches and constraints succeed.

## Dependencies
Depends on Toy operation ODS definitions and MLIR pattern TableGen support. The native code call assumes the constant attribute supports reshape to the result shaped type.

## Integration Points
Consumed by Ch3 `CMakeLists.txt` through `mlir_tablegen(... -gen-rewriters)` and included by `ToyCombine.cpp`. Requires `ReshapeOp` to declare `hasCanonicalizer = 1` in `Ops.td`.

## Risks
Native C++ snippets in TableGen are checked only when generated code compiles. Pattern replacement must preserve types and semantics, especially for reshaping constants. Constraint mistakes can produce invalid IR or missed optimizations.

## Test/Build Signals
Build signal is generated `ToyCombine.inc`. Runtime signal is `toyc-ch3 -emit=mlir -opt` showing fewer reshape operations for nested, constant, or identical-type reshape cases.
