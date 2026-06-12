# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/Transforms/DecomposeGenericByUnfoldingPermutation.cpp

## Purpose

`DecomposeGenericByUnfoldingPermutation.cpp` rewrites `linalg.generic` inputs whose projected-permutation indexing maps encode transpose and/or broadcast behavior. It unfolds that implicit behavior into explicit `linalg.transpose` and `linalg.broadcast` operations, then rebuilds the generic with identity maps for those inputs.

This is useful as a preprocessing step for named-op recognition and other analyses that prefer explicit transpose/broadcast ops over affine-map-encoded projections.

## Important APIs/data structures

- `DecomposeProjectedPermutation` is the single `OpRewritePattern<GenericOp>` in the file.
- `computeTransposeBroadcast()` inspects a projected-permutation `AffineMap` and returns a transpose permutation plus broadcast dimensions.
- `populateDecomposeProjectedPermutationPatterns()` registers the pattern.
- The rewrite uses `tensor::EmptyOp` destinations, `linalg::TransposeOp`, `linalg::BroadcastOp`, and a replacement `linalg::GenericOp` that takes over the original region.

## Control Flow

The pattern matches only pure tensor `linalg.generic` ops that are not single-input-output, are not single-yield trivial ops, and have all-parallel loops. Every operand indexing map must be a projected permutation. All operand shapes must be static because the rewrite constructs new `tensor.empty` operations for transpose and broadcast results.

For each DPS input operand, the pattern skips identity maps. For non-identity projected permutations, it computes whether a transpose is needed by checking monotonicity of map results, and computes broadcast dimensions by identifying loop dimensions not referenced by the map. If a transpose is needed, it rebases the permutation into operand-rank coordinates and emits `linalg.transpose` into a static-shape empty tensor. If broadcast dimensions remain, it emits `linalg.broadcast` into an empty tensor shaped like the full generic iteration space.

After processing inputs, any changed input map is replaced with a multidimensional identity map. The new generic is created with updated inputs, original outputs, updated maps, and original iterator types. The original region body is moved into the new op, and original results are replaced with new results.

## Dependencies

- Linalg IR: `GenericOp`, `TransposeOp`, `BroadcastOp`, iterator and indexing map APIs.
- Tensor dialect `tensor::EmptyOp` for materializing explicit operation destinations.
- Affine map and affine dim expression APIs for projected-permutation analysis.
- Standard MLIR pattern rewriting and region movement.

## Integration Points

- `populateDecomposeProjectedPermutationPatterns` plugs into Linalg rewrite pipelines that want to expose broadcast/transpose before named-op specialization.
- The resulting explicit `linalg.transpose` and `linalg.broadcast` operations can be consumed by named-op recognition, canonicalization, fusion, and later lowering passes.
- The original generic body is preserved verbatim by moving the region to the replacement op.
- Output operands and their maps are preserved, so the transformation is focused on input operand access normalization.

## Risks

- Dynamic operand shapes are rejected. Supporting them would require deriving runtime `tensor.empty` dimensions from the iteration space.
- The file assumes all maps are projected permutations before decomposing any input. A single unsupported operand blocks the whole rewrite.
- Static `outputShape` comes from generic loop ranges; if shape inference is not exact, broadcast destination construction would be wrong.
- The transformation only rewrites DPS inputs, not output maps.
- Rebased transpose permutation logic is subtle for mixed transpose+broadcast maps; incorrect rebasing would reorder data incorrectly.

## Test/build signals

- Build signal is inclusion in `MLIRLinalgTransforms`.
- Positive tests should cover pure transpose, pure broadcast, and mixed transpose+broadcast projected permutations.
- Negative tests should cover dynamic shapes, non-projected affine maps, non-parallel loops, single-input-output generics, and trivial single-yield generics.
- IR checks should verify emitted `linalg.transpose`, `linalg.broadcast`, identity input maps in the replacement generic, and preservation of the original region body.
