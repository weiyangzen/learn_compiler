# Research: sources/llvm-project/mlir/examples/toy/Ch5/mlir/ShapeInferencePass.cpp

## Purpose
Implements Chapter 5 Toy intra-procedural shape inference. It resolves dynamically shaped Toy operation results inside a `toy.func` before canonicalization and affine lowering.

## Important APIs/data structures
The pass is `ShapeInferencePass : PassWrapper<..., OperationPass<toy::FuncOp>>`, created by `mlir::toy::createShapeInferencePass()`. It uses a `SmallPtrSet` worklist and the generated `ShapeInference` interface.

## Control flow
The pass walks the function, collects operations with any non-ranked result type, then repeatedly selects operations whose operands are all ranked tensors. Ready operations are removed and asked to `inferShapes()`. Remaining operations at fixpoint cause pass failure.

## Dependencies
Depends on Toy dialect, pass and interface headers, generated interface definitions, MLIR operation/type/pass APIs, `RankedTensorType`, LLVM algorithms, debug logging, and raw streams.

## Integration points
Nested under `toy.func` by `toyc.cpp` when optimizations or affine lowering are requested. Affine lowering depends on this pass producing ranked tensor result types.

## Risks
The pass cannot infer through unresolved dynamic operands or operations lacking the interface. It assumes all operand types being ranked tensors is the readiness condition, which fits Toy tensors but is narrow.

## Test/build signals
`toyc-ch5 -emit=mlir -opt` should show ranked result types after inference. `toyc-ch5 -emit=mlir-affine` is an end-to-end signal because lowering requires these shapes.
