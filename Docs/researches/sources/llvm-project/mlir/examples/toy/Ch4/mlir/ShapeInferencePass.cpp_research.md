# Research: sources/llvm-project/mlir/examples/toy/Ch4/mlir/ShapeInferencePass.cpp

## Purpose
Defines the Chapter 4 Toy shape inference pass. The pass resolves dynamically shaped Toy tensor results inside `toy.func` operations by invoking each operation's generated `ShapeInference` interface implementation.

## Important APIs/data structures
The key type is `ShapeInferencePass`, an `OperationPass<toy::FuncOp>`, exposed via `mlir::toy::createShapeInferencePass()`. It uses `SmallPtrSet<Operation *, 16>` as a worklist and generated interface definitions from `toy/ShapeInferenceOpInterfaces.cpp.inc`.

## Control flow
The pass walks a Toy function, adds any operation with non-ranked result types to the worklist, repeatedly selects an operation whose operands are all ranked tensors, and calls `inferShapes()`. If no ready operation remains and the worklist is not empty, the pass fails with a function-level diagnostic.

## Dependencies
Depends on Toy dialect declarations, pass declarations, the shape inference interface header, MLIR operation/type APIs, `RankedTensorType`, LLVM set/algorithm helpers, and debug logging.

## Integration points
The pass is nested under `toy.func` in `toyc.cpp` after inlining and before canonicalization/CSE. It relies on operations in `Dialect.cpp` implementing `inferShapes`.

## Risks
Operations that return dynamic shapes but do not implement `ShapeInference` cause failure. Cyclic or unresolved generic values leave the worklist non-empty. The pass treats all non-ranked results as needing inference, including operations outside the intended Toy subset.

## Test/build signals
Good signals are `toyc-ch4 -emit=mlir -opt` on programs with literals, transpose, add, mul, casts, and function calls. Expected failures should cover operations without the interface and unresolved dynamic shapes.
