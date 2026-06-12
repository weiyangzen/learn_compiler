# Research: sources/llvm-project/mlir/include/mlir/Dialect/Linalg/IR/LinalgRelayoutOps.td

## Purpose

`LinalgRelayoutOps.td` declares Linalg `pack` and `unpack` operations, which move tiled layout conversion functionality into the Linalg dialect. These operations convert between ordinary tensor or memref layouts and tiled packed layouts, optionally including outer-dimension permutations and boundary padding.

The file is a TableGen operation definition source. It defines a shared relayout base class, operation operands and attributes, custom builders, helper declarations, verifier/folder/canonicalization flags, and custom assembly-format hooks.

## Important APIs and Data Structures

- `class Linalg_RelayoutOp` is the shared base for `linalg.pack` and `linalg.unpack`. It adds `OpAsmOpInterface`, `DestinationStyleOpInterface`, `LinalgRelayoutOpInterface`, `ConditionallySpeculatable`, `MemoryEffectsOpInterface`, `ReifyRankedShapedTypeOpInterface`, and a type-match constraint between `dest` and `result`.
- Shared helper declarations include `getSourceRank()`, `getDestRank()`, `getSourceType()`, `getDestType()`, `getDpsInitsMutable()`, `getSpeculatability()`, `getDimAndTileMapping()`, `getMixedTiles()`, `getStaticTiles()`, `getAllOuterDims()`, and `getTiledOuterDims()`.
- `Linalg_PackOp` converts a source tensor or memref of rank `n` into rank `n + k` packed form. Its operands and attributes are `source`, `dest`, optional `padding_value`, optional `outer_dims_perm`, mandatory `inner_dims_pos`, variadic dynamic `inner_tiles`, and `static_inner_tiles`.
- `Linalg_UnPackOp` converts a packed source tensor or memref of rank `n` into rank `n - k` unpacked form. It has `source`, `dest`, optional `outer_dims_perm`, mandatory `inner_dims_pos`, variadic dynamic `inner_tiles`, and `static_inner_tiles`.
- Pack-specific helpers include `getResultShape`, `inferPackedTensorType`, `inferPackedMemRefType`, `inferPackedShape`, `requirePaddingValue`, `requirePaddingValueStrict`, `createDestinationTensor`, `createTransposedClone`, and `isLikePad`.
- Unpack-specific helpers include `createDestinationTensor`, `createTransposedClone`, `canFoldSliceOp`, and `isLikeUnPad`.

## Control Flow

The pack operation takes source dimensions, chooses dimensions listed in `inner_dims_pos`, tiles those dimensions by `inner_tiles`, appends the tile dimensions as the least-significant result dimensions, and optionally permutes the outer dimensions with `outer_dims_perm`. If `padding_value` is present, high padding fills boundary elements needed to complete partial tiles.

The unpack operation reverses the relationship. It verifies that the trailing packed dimensions match `inner_tiles`, optionally applies `outer_dims_perm` before combining dimensions, multiplies tiled outer dimensions by their corresponding inner tile sizes, and writes into the destination shape. It may drop padding introduced by pack, so the packed source can contain at least as many elements as the unpacked destination.

Both operations are destination-style. Tensor forms produce an optional tensor result matching `dest`; memref forms perform effects through the destination and may have no tensor result. Custom assembly formats handle the compact syntax shown in the file examples.

## Dependencies

The file includes `LinalgBase.td`, `DestinationStyleOpInterface.td`, `SideEffectInterfaces.td`, `InferTypeOpInterface.td`, `LinalgInterfaces.td`, `RelayoutOpInterface.td`, and `OpAsmInterface.td`.

It depends on MLIR TableGen types and traits such as `TensorOrMemRef`, `AnyType`, `Optional`, `AnyRankedTensor`, `DenseI64ArrayAttr`, `Variadic<Index>`, `DefaultValuedOptionalAttr`, `AttrSizedOperandSegments`, `OpBuilder`, `CArg`, `OpFoldResult`, `RankedTensorType`, `MemRefType`, `SmallVector`, `DenseMap`, `ArrayRef`, `Speculation::Speculatability`, and `tensor::ExtractSliceOp`.

The generated declarations require C++ implementations for verification, speculation, shape reification, custom parsing/printing, folding, canonicalization, destination tensor creation, type inference, and transposed cloning.

## Integration Points

`linalg.pack` and `linalg.unpack` integrate layout transformations with the Linalg dialect's destination-style and relayout interfaces. This gives tiling, packing, vectorization, bufferization, canonicalization, and shape reification passes a common operation-level contract for packed layouts.

`LinalgRelayoutOpInterface` is the main integration point for generic relayout handling. `OpAsmOpInterface` provides stable result naming. `MemoryEffectsOpInterface` and `ConditionallySpeculatable` allow analysis and motion where safe. `ReifyRankedShapedTypeOpInterface` allows downstream passes to materialize result dimensions.

The clone helpers integrate with transformations that reorder inner tile dimensions or outer dimensions. `canFoldSliceOp` integrates unpack with tensor slice folding. `isLikePad` and `isLikeUnPad` connect relayout operations to simpler padding/unpadding canonicalization cases.

## Risks

Pack padding rules are subtle. Without `padding_value`, imperfectly divisible tiled dimensions are undefined behavior. With `padding_value`, only required high padding is allowed; artificial extra padding is undefined behavior.

Dynamic shapes limit static verification. The file provides both permissive and strict `requirePaddingValue` helpers, which signals that passes must be deliberate about whether unknown dimensions are assumed safe or assumed to require padding.

Dimension-order attributes must be valid permutations of the relevant ranks. Incorrect `inner_dims_pos`, `outer_dims_perm`, or `inner_tiles` ordering changes physical layout and can break producer-consumer compatibility.

Tensor and memref behavior share one operation definition but differ in result/effect behavior. Bufferization and memory-effect implementations must preserve the destination-style contract for both forms.

## Test and Build Signals

Useful build signals are successful TableGen generation, compilation of custom parser/printer methods, verifiers, folders, canonicalization patterns, memory effects, speculation, shape reification, and type inference helpers for both operations.

Useful test signals include parser/printer coverage for static and dynamic tiles, tensor and memref forms, with and without padding, with and without `outer_dims_perm`; verifier tests for invalid permutations, rank mismatches, tile mismatches, missing required padding, and artificial padding; canonicalization/folding tests for `isLikePad`, `isLikeUnPad`, transposed clones, and slice folding; and round-trip transformation tests where pack followed by compatible unpack preserves logical tensor shape and contents.
