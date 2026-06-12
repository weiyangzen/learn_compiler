# Research: sources/llvm-project/mlir/lib/Dialect/MemRef/IR/ValueBoundsOpInterfaceImpl.cpp

## Purpose

This file registers external `ValueBoundsOpInterface` models for selected MemRef operations. The models teach MLIR's value-bounds constraint system how to derive symbolic bounds for memref dimensions and index-valued MemRef ops.

## Important APIs/data structures

- `ValueBoundsOpInterface::ExternalModel` is used to attach models without changing the operation declarations.
- `ValueBoundsConstraintSet` receives equality and inequality constraints.
- `AllocOpInterface<AllocOp>` and `AllocOpInterface<AllocaOp>` bind allocated result dimensions to mixed allocation sizes.
- `CastOpInterface` forwards dimensions through memref-to-memref casts.
- `DimOpInterface` constrains dimension results to be non-negative and, for constant dimension indices, equal to the source shaped dimension.
- `ExpandShapeOpInterface`, `CollapseShapeOpInterface`, `SubViewOpInterface`, `GetGlobalOpInterface`, and `RankOpInterface` describe dimension/rank facts for their respective ops.

## Control Flow

Each external model implements either `populateBoundsForShapedValueDim` or `populateBoundsForIndexValue`. Allocation and expand/subview models bind result dimensions directly to mixed sizes. Cast forwards the queried dimension to the source expression if both source and result are memrefs. `DimOp` first adds a non-negative lower bound, then adds equality when its dimension operand is constant.

`CollapseShapeOpInterface` multiplies all source dimension expressions in the reassociation group to derive the collapsed dimension. `SubViewOpInterface` skips rank-reduced dimensions using `getDroppedDims()` and maps the requested result dimension back to the corresponding subview size. Registration attaches all models as a MemRef dialect extension.

## Dependencies

The file depends on MemRef IR and `ValueBoundsOpInterface`. It also relies on MemRef helpers such as mixed sizes, reassociation indices, static global memref types, and subview dropped-dimension computation.

## Integration Points

`registerValueBoundsOpInterfaceExternalModels` is the entry point for dialect registries that want MemRef-aware bounds reasoning. Consumers include analyses and transforms that prove dimension relationships, simplify affine constraints, or reason about shaped value bounds across MemRef operations.

## Risks

The models encode structural equalities but not all verifier constraints. `DimOp` only connects to source dimensions when the index is constant. `CollapseShapeOpInterface` builds products of dimension expressions, which can become complex or imprecise for dynamic dimensions. `SubViewOpInterface` depends on correct rank-reduction mask inference from `SubViewOp::getDroppedDims()`.

## Test/build signals

Build coverage comes from compiling the MemRef IR support library with the value-bounds interface. Useful tests should query bounds through alloc/alloca, cast, dim, rank, globals, subview rank reduction, collapse reassociation groups, and expand shape output sizes.
