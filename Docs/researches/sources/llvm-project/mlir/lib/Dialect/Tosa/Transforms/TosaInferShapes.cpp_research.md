# Research: sources/llvm-project/mlir/lib/Dialect/Tosa/Transforms/TosaInferShapes.cpp

## Purpose
Implements the TOSA shape inference pass. It propagates inferred shaped types through TOSA operations, descends into TOSA `if` and `while` regions, optionally folds shape expressions, and optionally updates function return types.

## Important APIs/data structures
- `TypeModificationState` records old value types, supports speculative rollback, and inserts `tensor.cast` operations on commit for non-refinable users.
- `ValueKnowledge` from TOSA shape utilities is used to join and meet partial shape knowledge.
- `canBeRefined` identifies users that can accept refined types directly.
- `TosaInferShapes` is the generated pass adapter.

## Control Flow
`runOnOperation` propagates shapes through the function body, commits type updates, folds dead `tosa.const_shape` operations when requested, validates same-rank traits, and may rewrite function return types. `tosa.if` operands refine block arguments before recursively visiting regions. `tosa.while_loop` uses a fixed-point loop over body yields with a local rollback state before committing final region argument types.

## Dependencies
Depends on TOSA ops, TOSA shape utilities, tensor casts, `InferShapedTypeOpInterface`, `InferTypeOpInterface`, `OperationFolder`, and MLIR fold/dead-op utilities.

## Integration Points
Used by TOSA pipelines before validation or lowering when dynamic result types need refinement. It preserves compatibility with non-inference consumers by inserting `tensor.cast`. Function-boundary conversion integrates with pipelines that expect refined external signatures.

## Risks
The while-loop algorithm relies on a unique `tosa.yield` in the body and asserts that invariant. Type refinement can expose verifier issues in users not marked as refinable. Function return conversion walks all `func.return` operations into one accumulated return-type vector, so multi-return-region functions would need careful validation.

## Test/build signals
Useful tests include straight-line inference, shape-expression folding, `tosa.if` region argument refinement, fixed-point `tosa.while_loop` refinement, non-TOSA users requiring `tensor.cast`, and `convertFunctionBoundaries` behavior.
