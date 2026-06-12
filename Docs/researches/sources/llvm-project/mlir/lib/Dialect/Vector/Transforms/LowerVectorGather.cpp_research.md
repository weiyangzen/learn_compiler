# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/LowerVectorGather.cpp

## Purpose
This file lowers `vector.gather` in two phases: first unrolling multi-dimensional gathers toward 1-D gathers, and then optionally converting 1-D gathers into conditional scalar/vector loads or tensor extracts.

## Important APIs/data structures
- `UnrollGather` uses `unrollVectorOp` to split higher-rank gathers along the outermost dimension.
- `RemoveStrideFromGatherSource` rewrites gathers from certain strided `memref.subview` sources into gathers from a collapsed flat memref with scaled indices/offsets.
- `Gather1DToConditionalLoads` scalarizes 1-D gather into `scf.if`-guarded lane accesses.
- Uses `affine::AffineLinearizeIndexOp` and `AffineDelinearizeIndexOp` for multi-dimensional memref index reconstruction.
- `populateVectorGatherLoweringPatterns` and `populateVectorGatherToConditionalLoadPatterns` expose the two pattern groups.

## Control Flow
Unrolling extracts per-row indices, masks, and passthrough slices and emits lower-rank gather ops. Stride removal matches only subviews of rank-2 sources with one static stride equal to the source trailing dimension and static offset. Conditional-load lowering requires rank-1 fixed-width result vectors, then loops over lanes, checks the mask lane, computes load indices, performs a vector load or tensor extract in the then branch, and preserves passthrough in the else branch.

## Dependencies
The file depends on Affine, Arith, MemRef, SCF, Tensor, structured op utilities, Vector IR, lowering declarations, Vector utils, and core type/pattern APIs.

## Integration Points
Gather lowering integrates with transfer/mask lowering because masked gather can first be converted from `vector.mask` into a masked `vector.gather`. Conditional loads bridge gather semantics to scalar control flow and ordinary vector loads.

## Risks
The strided-source rewrite is deliberately narrow: rank-2 source, one static stride, static subview offset, and stride matching the trailing dimension. Conditional scalarization rejects scalable vectors and memrefs whose minor stride is not unit unless loading a single element. Lane-by-lane `scf.if` expansion can significantly increase IR size.

## Test/build signals
Tests should exercise multi-rank gather unrolling, strided subview normalization, 1-D conditional load lowering for memref and tensor bases, multi-dimensional memref delinearization, and rejection of scalable vectors.
