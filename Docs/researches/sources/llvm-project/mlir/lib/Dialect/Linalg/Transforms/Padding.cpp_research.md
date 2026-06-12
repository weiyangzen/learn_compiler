# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/Padding.cpp

## Purpose

This file implements padding for `LinalgOp` tensor operations. It pads selected operand dimensions to static bounding boxes or specified multiples, clones the Linalg op on padded operands, optionally copies results back to original destinations, and supports padding hoisting.

## Important APIs/data structures

- `linalg::rewriteAsPaddedOp` rewrites a tensor `LinalgOp` into padded operands, a cloned padded op, and replacement values.
- `mlir::linalg::padAndHoistLinalgOp` pads a Linalg op and then hoists selected `tensor.pad` operations.
- `LinalgPaddingOptions` controls padding dimensions, pad-to-multiple values, explicit padding values, `nofold` flags, transpose/hoist controls, and copy-back mode.
- `PaddedShape` stores padded shape state, dynamic dimensions, and per-dimension `PaddingInfo`.
- `padOperandToSmallestStaticBoundingBox` performs operand-level padding.

## Control Flow

`PaddedShape::initialize` starts from the operand shape and the operand indexing map, finds operand dimensions affected by requested loop padding dimensions, records explicit sizes or computes constant upper bounds with `ValueBoundsConstraintSet`, and reports whether the operand already has the requested shape. `computePadding` then rounds requested sizes up to the configured multiple and records static or dynamic padded dimensions.

`rewriteAsPaddedOp` rejects non-tensor Linalg ops, pads every operand after the original op, reifies original result shapes, clones the op using padded operands, and slices padded results back to original shapes. If copy-back is enabled, it emits either `linalg.copy` or `bufferization.materialize_in_destination` into original DPS init tensors. `padAndHoistLinalgOp` calls this rewrite with no copy-back, hoists requested pads when static shapes allow it, and replaces the original op.

## Dependencies

The implementation depends on Linalg transforms, affine ops, bufferization, complex constants, tensor IR, and `ValueBoundsOpInterface`. It also uses `hoistPaddingOnTensors`, `makeComposedPadHighOp`, and Linalg cloning/reification utilities.

## Integration Points

This is a core padding utility for Linalg optimization pipelines, especially before tiling, vectorization, or packing. The copy-back modes connect padding with destination-style tensor semantics and downstream bufferization.

## Risks

Padding requires tensor semantics and static upper-bound computation unless explicit sizes are supplied. A missing padding value fails the rewrite. Hoisting skips non-static padded shapes. Copy-back changes the visible result path and must preserve destination identity. Complex padding assumes `ArrayAttr` constants.

## Test/build signals

Build signals include linking against value bounds, tensor, bufferization, and padding-hoist utilities. Test signals should cover explicit and inferred padding sizes, dynamic dimensions with computed bounds, nofold behavior, no-copy and copy-back modes, complex constants, failed bound computation, hoist success and skip cases, and preservation of original result shapes through slices.
