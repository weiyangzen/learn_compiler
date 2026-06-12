# Research: sources/llvm-project/mlir/lib/Dialect/Tensor/IR/TensorInferTypeOpInterfaceImpl.cpp

## Purpose

This file implements external `ReifyRankedShapedTypeOpInterface` models for selected tensor operations. It provides shape reification for `tensor.expand_shape`, `tensor.collapse_shape`, and `tensor.pad`.

## Important APIs/data structures

- `getCollapsedOutputDimFromInputShape` computes one collapsed result dimension from source dimensions and reassociation maps.
- `getCollapsedOutputShapeFromInputShape` maps that helper across all collapsed result dimensions.
- `ReifyCollapseShapeOp` reifies `CollapseShapeOp` result shape from source shape and reassociation maps.
- `ReifyExpandShapeOp` reifies `ExpandShapeOp` result shape from its mixed output shape.
- `ReifyPadOp` reifies `PadOp` result shape from source dimensions plus low and high padding.
- `registerInferTypeOpInterfaceExternalModels` attaches the models to tensor ops through a dialect registry extension.

## Control Flow

Collapse-shape reification returns static dimension attributes when available. For dynamic collapsed dimensions, it builds a product expression over the corresponding source dimensions using affine symbols and `tensor.dim`, then emits a composed affine apply.

Expand-shape reification forwards the operation's mixed output shape directly.

Pad reification iterates over each source rank dimension. Static result dimensions become index attributes. Dynamic result dimensions are computed as `source_dim + low_pad + high_pad` through a folded affine apply and converted to an index value when needed.

Registration adds an extension for `TensorDialect` that attaches the three external models when the dialect is available.

## Dependencies

The file includes tensor infer-type interface declarations, affine ops, arith utilities, tensor IR, infer type interface, and LLVM small-vector extras. It uses `AffineMap`, affine expression construction, `tensor::DimOp`, `affine::makeComposedAffineApply`, `affine::makeComposedFoldedAffineApply`, `getValueOrCreateConstantIndexOp`, and `ReifiedRankedShapedTypeDims`.

## Integration Points

This target is separate from the core tensor dialect. Clients that need shape reification must link and call `registerInferTypeOpInterfaceExternalModels`. The models satisfy promised reification interfaces declared by `TensorDialect::initialize` for expand-shape, collapse-shape, and pad operations.

## Risks

Collapse reification assumes reassociation maps contain affine dim expressions with usable first and last positions. Pad reification assumes low/high padding arrays align with source rank. Dynamic calculations depend on affine composition and constant folding preserving index-typed shape values. Missing registration leaves the promised interfaces unavailable to consumers.

## Test/build signals

`MLIRTensorInferTypeOpInterfaceImpl` builds this file and links affine, IR, infer type interface, support, and tensor dialect. Tests should reify shapes for static and dynamic collapse-shape, expand-shape with mixed static/dynamic output dimensions, and pad with static and dynamic padding-derived result dimensions.
