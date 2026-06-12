# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/Transforms.cpp

## Purpose

`Transforms.cpp` implements functional helper APIs and rewrite-pattern bodies for core Linalg transformations. The file covers loop peeling, pack/unpack lowering, Linalg operand packing, pack transposition, greedy matmul packing, pad decomposition, extract-slice/pad swapping, special decomposition of pack/unpack with unit outer dimensions, and downscaling of size-one windowed convolutions.

## Important APIs/data structures

- Public transformation helpers include `peelLoop`, `peelLoops`, `lowerPack`, `lowerUnPack`, `pack`, `packTranspose`, `packMatmulGreedily`, and `downscaleSizeOneWindowedConvolution`.
- Pattern entry points include `CopyVectorizationPattern`, `DecomposePadOpPattern`, `ExtractSliceOfPadTensorSwapPattern`, `DecomposeOuterUnitDimsPackOpPattern`, `DecomposeOuterUnitDimsUnPackOpPattern`, and `DownscaleSizeOneWindowedConvolution`.
- Pattern population APIs include `populateDecomposeConvolutionPatterns`, `populateDecomposePackUnpackPatterns`, and `populateDecomposePadPatterns`.
- Packing metadata helpers include `packLinalgMetadataOnce`, `PackedOperandsDim`, `PackedOperandsDimList`, `permuteShape`, `transposeOneLinalgOperandAndReplace`, and permutation normalization helpers for rank-reduced pack/unpack cases.
- Convolution downscaling helpers include `getResultIndicesReferencingDims`, `createRankReducingExtractSlice`, and `dropDimsAndCompress`.

## Control Flow

Loop peeling dispatches by op type and currently peels `scf.for` loops through SCF utilities. Pack lowering rewrites tensor `linalg.pack` into pad, expand-shape, and transpose operations, with a shortcut to insert-slice when the pack is pad-like and rank reduction is legal. Unpack lowering performs the inverse sequence: transpose to strip-mined layout, collapse-shape, extract-slice to destination shape, copy into the DPS destination, and replace the original op; unpad-like cases can collapse directly to extract-slice.

The generic `pack` transformation first rewrites a Linalg op's indexing maps and iterator list by appending packed dimensions. It then emits `linalg.pack` for each packed input/init operand, creates a packed `linalg.generic` that takes over the original body region, emits matching `linalg.unpack` for packed results, and replaces the original op. `packTranspose` creates transposed pack/unpack clones and rewrites the target Linalg operand's indexing map and operand value so the transposed packed layout is reflected in the computation.

`packMatmulGreedily` infers contraction dimensions, generalizes named ops when needed, interchanges loops to place the selected k/m/n dimensions in the desired minor order, optionally rounds packed sizes to requested multiples, and delegates to `pack`. Pad decomposition lowers `tensor.pad` to `tensor.empty` plus `linalg.fill` or `tensor.generate`, followed by `tensor.insert_slice` of the source. The extract-slice/pad swap pattern delegates to tensor tiling utilities and repairs rank-reduced slices.

The outer-unit pack/unpack decomposition patterns recognize pack/unpack operations whose tiled outer dimensions are all one. They replace these operations with rank-reduced tensor slices and `linalg.transpose`, inserting or extracting the inner tile as needed. Windowed convolution downscaling detects a 2D convolution dimension where both filter and output spatial sizes are one, drops the corresponding loop dimensions from affine maps and iterator types, rank-reduces operands, builds a smaller `linalg.generic`, optionally specializes it back to a named op, and inserts the result back into the original output shape.

## Dependencies

The file depends on Linalg transform declarations, affine ops, arith ops, func ops, Linalg IR and utilities, SCF transform utilities, tensor tiling and tensor utility helpers, vector ops, static value and indexing utilities, structured op utilities, and LLVM debug/interleaving/type-switch helpers. It also relies on Linalg named-op generalization/specialization and contraction/convolution dimension inference utilities declared elsewhere.

## Integration Points

These helpers are called by transform dialect operations, pass pipelines, and rewrite pattern population functions in the Linalg transform stack. Pack/unpack lowering integrates with tensor `PadOp`, `ExpandShapeOp`, `CollapseShapeOp`, `ExtractSliceOp`, `InsertSliceOp`, and `linalg.transpose`. Matmul packing integrates with contraction inference, generic-op interchange, and packing transforms. Convolution downscaling integrates with convolution-dimension inference and named-op specialization. The pattern classes are installed into `RewritePatternSet` instances by the populate functions at the end of the file.

## Risks

Many transforms assume pure tensor semantics and explicitly reject memref pack/unpack paths. Packing can fail when an indexing expression that must be packed is not a plain affine dimension expression. Pack/unpack decomposition has strict assumptions around unit outer dimensions, non-permuted non-unit untiled dimensions, rank-reduction legality, and tile-size availability. `pack` moves the original region body into a new generic op, so replacement order and result unpacking must preserve DPS/result ties. Greedy matmul packing depends on correct contraction inference and can create excessive IR when it materializes loop ranges. Downscaling convolution only handles 2D windowed cases and static loop ranges; wrong affine-map compression would misindex operands.

## Test/build signals

Build signals include successful compilation of Linalg transform libraries and pattern declarations. Test signals include MLIR rewrite tests for pack/unpack lowering, pad-like and unpad-like shortcuts, dynamic and static packed shapes, pack-transpose rewrites with matching unpack, greedy matmul packing orders and padding multiples, decompose-pad behavior with constant and non-constant padding regions, extract-slice-of-pad swapping with rank reduction, outer-unit pack/unpack decomposition, and size-one 2D convolution downscaling. Negative tests should cover memref pack/unpack rejection, unsupported affine packing expressions, illegal permutations, non-unit outer dims, and convolutions that are not eligible for dimension removal.
