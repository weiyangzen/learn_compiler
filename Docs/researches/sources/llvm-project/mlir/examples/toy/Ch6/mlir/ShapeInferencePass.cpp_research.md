# Research: sources/llvm-project/mlir/examples/toy/Ch6/mlir/ShapeInferencePass.cpp

## Purpose
Defines the chapter 6 Toy shape inference pass. It resolves dynamically shaped Toy tensor results into ranked tensor types before lowerings that require static loop bounds and memref types.

## Important APIs/Data Structures
`ShapeInferencePass` is an `OperationPass<toy::FuncOp>`. It uses `SmallPtrSet<Operation *, 16>` as a worklist and the generated `ShapeInference` op interface from `ShapeInferenceOpInterfaces.cpp.inc`. Public factory is `mlir::toy::createShapeInferencePass()`.

## Control Flow
For each Toy function, the pass walks operations and records any op with a non-ranked result. It repeatedly finds an operation whose operands are all ranked tensors, removes it from the worklist, and calls `inferShapes()` through the interface. If no ready operation exists and work remains, the pass emits an error and signals failure.

## Dependencies
Depends on Toy dialect definitions, `toy/ShapeInferenceInterface.h`, generated interface definitions, MLIR pass infrastructure, builtin tensor types, LLVM algorithms, and debug logging.

## Integration Points
Nested under `toy::FuncOp` in `toyc.cpp` when optimizations or affine/LLVM lowering are requested. It is the precondition provider for `LowerToAffineLoops.cpp`.

## Risks
Only operands that are `RankedTensorType` count as inferred, so non-tensor Toy types would need special handling. Operations with dynamic results but no `ShapeInference` implementation fail. Cyclic or underconstrained shapes leave the worklist non-empty.

## Test/Build Signals
Signals include `toy-shape-inference` pass errors and downstream affine lowering failures on unranked tensors. Tests should compare `-emit=mlir` with and without lowering and check transpose/add/mul/call shape propagation.
