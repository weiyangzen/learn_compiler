# Research: sources/llvm-project/mlir/examples/toy/Ch7/mlir/ShapeInferencePass.cpp

## Purpose
Defines the chapter 7 Toy shape inference pass. It resolves dynamic tensor results in Toy functions by invoking per-op shape inference interfaces.

## Important APIs/Data Structures
`ShapeInferencePass` is an `OperationPass<toy::FuncOp>` using `SmallPtrSet<Operation *, 16>` as a worklist. It includes generated `toy/ShapeInferenceOpInterfaces.cpp.inc` and calls the generated `ShapeInference` interface.

## Control Flow
The pass walks a Toy function and tracks operations whose result types are not ranked tensors. It repeatedly selects a worklist op whose operands are all ranked tensors and calls `inferShapes()`. If no more operations can be inferred and the worklist remains non-empty, it emits a function-level error and fails.

## Dependencies
Depends on Toy dialect/pass/interface headers, MLIR operation/type/pass support, builtin tensor types, LLVM algorithms, `SmallPtrSet`, and debug logging.

## Integration Points
Nested into the Toy function pipeline in `toyc-ch7`, after a canonicalizer and before later canonicalization/CSE and affine lowering.

## Risks
The helper predicates are tensor-specific. Ch7 introduces struct types, so any operation with a struct result is considered dynamic by `returnsDynamicShape`, while operands must be ranked tensors for readiness. Struct ops generally need canonicalization/folding before this pass or additional interface/type logic.

## Test/Build Signals
Signals include `toy-shape-inference` failures and downstream affine lowering failures from unresolved unranked tensors. Ch7 tests should include struct examples that are canonicalized before shape inference plus normal tensor add/mul/transpose shape propagation.
