# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/IR/ValueBoundsOpInterfaceImpl.cpp

## Purpose

This file registers an external `ValueBoundsOpInterface` model for `linalg::IndexOp`. The implementation lets MLIR's value-bounds analysis reason about the range of an index value produced inside a structured Linalg operation.

## Important APIs/data structures

- `ValueBoundsOpInterface::ExternalModel<IndexOpInterface, IndexOp>` attaches bounds behavior to `linalg.index`.
- `populateBoundsForIndexValue` is the interface hook that emits lower and upper constraints for an index result.
- `ValueBoundsConstraintSet` is used to express `index >= 0` and `index < operand dimension`.
- `LinalgOp::getShapesToLoopsMap()` maps flattened operand shape dimensions to loop dimensions.
- `ShapedType` is used to walk ranked operand dimensions and locate the operand dimension corresponding to the indexed loop.

## Control Flow

`populateBoundsForIndexValue` casts the payload operation to `IndexOp`, finds the surrounding `LinalgOp`, and asserts that the queried value is the index result. It first adds a non-negative bound. It then maps the `linalg.index` dimension through the shapes-to-loops map, walks the Linalg operands as a flattened list of shaped dimensions, and adds an upper bound against the matching operand dimension expression.

Registration is performed by `registerValueBoundsOpInterfaceExternalModels`, which adds a Linalg dialect extension and attaches `IndexOpInterface` to `IndexOp`.

## Dependencies

The file depends on Linalg IR definitions and the generic `ValueBoundsOpInterface`. It assumes Linalg operands are shaped values and that the shapes-to-loops map result for the index dimension is an `AffineDimExpr`.

## Integration Points

This implementation is registered through the dialect registry. It is aggregated by the Linalg transform interface registration path in `AllInterfaces.cpp`, so tools that register all Linalg external models get value-bounds support for `linalg.index`.

## Risks

The implementation relies on assertions for several invariants: the queried value must be the `IndexOp` result, the map result must be an affine dim expression, operands must be shaped, and the flattened dimension position must be valid. Invalid custom Linalg-like operations or malformed indexing maps could trip assertions in debug builds rather than producing graceful diagnostics.

## Test/build signals

Build coverage comes from compiling the Linalg IR/interface implementation and linking clients that call `registerValueBoundsOpInterfaceExternalModels`. Behavioral tests should exercise value-bounds queries on `linalg.index` for different operand ranks and indexing dimensions, including cases where the upper bound comes from a non-first operand.
