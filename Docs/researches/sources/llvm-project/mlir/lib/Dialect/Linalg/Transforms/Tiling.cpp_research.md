# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/Tiling.cpp

## Purpose

This file implements core Linalg tiling utilities. It computes loop ranges and tile sizes, tiles Linalg ops into SCF loop nests, supports partial reduction tiling with `scf.forall`, and registers canonicalization patterns useful after tiling.

## Important APIs/data structures

- `makeTiledLoopRanges` maps operand shape sizes and tile sizes to loop ranges while dropping zero-tiled dimensions.
- `transformIndexOps` offsets `linalg.index` operations after tiling.
- `computeStaticContinuousTileSizes` and `computeContinuousTileSizes` compute descending continuous tile decompositions.
- `computeStaticMultiTileSizes` and `computeMultiTileSizes` compute low/high tile sizes and trip counts.
- `tileLinalgOp` dispatches to `scf.for` or `scf.parallel` tiling based on `LinalgTilingOptions`.
- `tileReductionUsingForall` tiles partial reductions across `scf.forall` threads and merges reductions.
- `populateLinalgTilingCanonicalizationPatterns` registers cleanup patterns across affine, arith, memref, SCF, tensor, and Linalg ops.
- Core result containers include `TiledLinalgOp`, `ForallReductionTilingResult`, `ContinuousTileSizeSpecification`, `MultiSizeSpecification`, and `StaticMultiSizeSpecification`.

## Control Flow

The regular tiling path obtains tile sizes from `LinalgTilingOptions`, pads missing tile-size entries with zero, computes tiled loop ranges, applies interchange, optionally computes distribution proc info for leading parallel loops, generates an SCF loop nest, builds tiled operand slices with `makeTiledShapes`, clones the Linalg op on those slices, inserts tensor results back, offsets index ops, and returns the tiled op plus loop/result handles.

The reduction-forall path requires a Linalg destination-style op with one result and one reduction dimension mapped to threads. It creates initial partial-reduction tensors, builds an `scf.forall`, computes per-thread offsets and sizes, tiles or loop-tiles the cloned op inside the forall, inserts partial results with `tensor.parallel_insert_slice`, then calls the op's merge interface and replaces the original op.

## Dependencies

The file depends on affine, arith utilities, control-flow, Linalg IR/transforms, memref, SCF transforms, tensor IR, indexing/static value utilities, fold utilities, and generated Linalg pass/op lists.

## Integration Points

These utilities underpin Linalg tiling passes and transformation APIs. They interact with `LinalgTilingOptions`, distribution callbacks, `GenerateLoopNest`, `PartialReductionOpInterface`, tensor destination helpers, and post-tiling canonicalization.

## Risks

Zero tile sizes remove loop dimensions and require careful index remapping. Dynamic tile-size computations can emit runtime assertions. Interchange and distribution only apply to retained tiled loops. `tileReductionUsingForall` has strict support limits: one result, one reduction dimension, destination-style Linalg op, and matching thread/tile specifications. Partial tile bound checks must avoid negative sizes.

## Test/build signals

Build signals include generated tiling pass definitions and canonicalization pattern expansion for Linalg structured ops. Test signals should cover zero tile dimensions, interchange, SCF for and parallel loop tiling, distribution callbacks, index-op offsetting, static and dynamic multi-size tile calculations, runtime assertions, forall reduction tiling, merge failures, and post-tiling canonicalization.
