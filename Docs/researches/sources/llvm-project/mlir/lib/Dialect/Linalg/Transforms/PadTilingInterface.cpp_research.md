# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/PadTilingInterface.cpp

## Purpose

This file pads operations that implement `TilingInterface`. It computes padded operand shapes from iteration-domain sizes and indexing maps, clones the operation on padded tensors, and extracts slices matching the original result shapes.

## Important APIs/data structures

- `linalg::computePaddedShape` computes an operand's padded tensor shape from an indexing map, loop sizes, and `PadTilingInterfaceOptions`.
- `linalg::computeIndexingMapOpInterfacePaddedShape` adapts the shape computation for ops implementing `IndexingMapOpInterface`.
- `linalg::rewriteAsPaddedOp` is the main transformation and returns `PadTilingInterfaceResult`.
- `PadTilingInterfaceOptions` supplies `paddingSizes`, `padToMultipleOf`, and `paddingValues`.
- `PadSizeComputationFunction` customizes padded-shape computation per operand.
- Local helpers include `getFullRankPaddingSizes`, `extractConstantMultiplier`, and `padOperand`.

## Control Flow

The rewrite first fills missing padding values with zero attributes and rejects memref operands. It obtains the iteration domain from the target operation and walks all operands. Scalar-like operands are preserved, while ranked tensor operands are padded using the supplied shape computation callback. Padding materializes constants, complex constants, or poison values and creates high-padding `tensor.pad` operations through `makeComposedPadHighOp`.

After all operands are prepared, the code reifies original result shapes, clones the operation with padded operands and padded result tensor types, then creates `tensor.extract_slice` operations from the padded results back to the original reified sizes.

## Dependencies

The file depends on affine ops, complex constants, tensor IR, UB poison matching, static value utilities, builtin type interfaces, `IndexingMapOpInterface`, and `TilingInterface`. It uses affine apply composition to express dynamic padded dimensions.

## Integration Points

The entry point is useful for generic tiling-interface based transformations that want padding without depending on Linalg-specific `LinalgOp` APIs. It integrates with `makeComposedPadHighOp`, `reifyResultShapes`, `clone`, and indexing-map based operand shape inference.

## Risks

The padded-shape computation supports only limited projected-permutation-like affine forms and simple constant multipliers. Unsupported maps may produce conservative or incorrect results if extended carelessly. `rewriteAsPaddedOp` assumes tensor semantics and enough padding values for every tensor operand. Padding values must be representable as constants or poison.

## Test/build signals

Build signals include successful use of `PadTilingInterfaceOptions` and `PadTilingInterfaceResult` declarations. Test signals should include default zero padding values, explicit padding sizes, padding to multiples, affine maps with summed dimensions or constant multipliers, scalar operands, memref rejection, poison padding, complex padding, and correct extraction of original result shapes.
