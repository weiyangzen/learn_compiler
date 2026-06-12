# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/IR/ValueBoundsOpInterfaceImpl.cpp

## Purpose

This file registers external `ValueBoundsOpInterface` models for selected Tensor dialect operations. These models let MLIR's value-bounds analysis derive affine constraints for tensor dimensions and tensor-related index values.

## Important APIs/data structures

- External models are provided for `CastOp`, `CollapseShapeOp`, `DimOp`, `EmptyOp`, `ExpandShapeOp`, `ExtractSliceOp`, `PadOp`, and `RankOp`.
- Each shaped-value model implements `populateBoundsForShapedValueDim`; index-result models implement `populateBoundsForIndexValue`.
- The main data structure is `ValueBoundsConstraintSet`, using expressions from `cstr.getExpr(...)` and constraints through `cstr.bound(...)`.

## Control flow

Each model asserts that the queried value is the op result it knows how to describe, then adds equality or lower-bound constraints. Cast maps ranked result dimensions to ranked source dimensions. Collapse multiplies dimensions from the reassociation group. `tensor.dim` is constrained non-negative and equals the source dimension when the index is constant. Empty and expand expose their mixed size/output-shape entries. Extract-slice maps rank-reduced result dimensions back to non-dropped mixed sizes. Pad expresses result size as source size plus low and high padding. Rank returns a constant rank when the operand type is ranked.

Registration installs all models as Tensor dialect extensions and notes that destination-style ops do not need these models for shaped OpResult queries.

## Dependencies

The file depends only on Tensor dialect declarations and the `ValueBoundsOpInterface`. It also relies on Tensor op helper methods such as `getMixedSizes`, `getMixedOutputShape`, `getDroppedDims`, `getMixedLowPad`, and `getMixedHighPad`.

## Integration points

- `registerValueBoundsOpInterfaceExternalModels` is the public registration hook.
- Analyses and transformations using `ValueBoundsConstraintSet` can reason about Tensor op dimensions without Tensor ops directly implementing the interface in their class definitions.
- The implementation feeds downstream bounds simplification, tile-size reasoning, and shape-related affine reasoning.

## Risks

- Collapse shape multiplies source dimension expressions, so it assumes reassociation groups are valid and non-empty as verified elsewhere.
- `tensor.dim` only binds exact source dimensions for constant indices; non-constant indices only get a non-negative bound.
- Extract-slice rank-reduction mapping depends on `getDroppedDims`; ambiguity in dropped unit dims can affect constraints.
- Pad uses mixed low/high padding expressions directly, so invalid negative padding would produce misleading bounds if admitted elsewhere.

## Test/build signals

Build signals are successful compilation against `MLIRValueBoundsOpInterface`. Test signals should query value bounds for casts, empty/expand/extract-slice/pad dimensions, collapsed products, `tensor.dim` with constant and non-constant indices, and `tensor.rank` on ranked versus unranked tensors.
