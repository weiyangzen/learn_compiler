# Research: sources/llvm-project/mlir/lib/Dialect/Linalg/TransformOps/GPUHeuristics.cpp

## Purpose

This file implements GPU-oriented heuristics used by Linalg transform ops, currently centered on mapping small static copy-like operations to GPU thread dimensions and vector widths.

## Important APIs/data structures

- `transform::gpu::CopyMappingInfo` stores status, vector size, per-dimension thread counts, bounding tile sizes, and GPU thread mapping attributes.
- `CopyMappingInfo::Status` distinguishes success, invalid mapping, and mappings that require predication.
- `maxContiguousElementsToTransfer` computes a vector length constrained by desired alignment, contiguous dimension size, element bitwidth, and maximum vector load width.
- `inferNumThreads` and `inferNumThreadsImpl` choose per-dimension thread allocation.
- `gpu::GPUThreadMappingAttr` with `LinearDim0`, `LinearDim1`, and `LinearDim2` expresses transform-dialect mapping attributes.

## Control Flow

Construction starts by checking copy rank and computing the largest legal vector size on the most minor dimension. It calls `inferNumThreads`, which either tries to avoid predication by progressively reducing vector size or accepts predication with the original vector size. `inferNumThreadsImpl` scales the minor dimension by the vector size, uses `maximizeNumThreads` to choose a factorization bounded by total thread count, and records whether all requested threads are used.

After successful inference, the constructor computes smallest bounding tile sizes by ceiling-dividing copy sizes by assigned threads. It then chooses the last N linear GPU thread mappings so ranks one, two, and three map onto the linear thread dimensions consistently.

## Dependencies

The file depends on the GPU dialect for mapping attributes and LLVM utilities for ranges, math helpers, debug logging, and interleaved printing. It is consumed by transform ops such as `MapCopyToThreadsOp` in `LinalgTransformOps.cpp`.

## Integration Points

`MapCopyToThreadsOp` uses `CopyMappingInfo` to convert a static `linalg.copy` or `tensor.pad` shape into `scf.forall` mapping parameters. Debug output is tied to the `linalg-transforms` debug type.

## Risks

The heuristic only supports ranks one through three and assumes static shape information from its caller. `getFactors` currently pushes `val` after already iterating through all factors, so `val` is duplicated in the factor list; this is inefficient and can repeat search work. The algorithm treats insufficient threads for the vectorized minor dimension as invalid rather than trying broader remapping strategies.

## Test/build signals

Useful tests should cover rank-1/2/3 shapes, alignment-driven vector sizes, insufficient thread counts, and both predicated and non-predicated mappings. Build signals come from compiling `MLIRLinalgTransformOps` and any transform tests that exercise `map_copy_to_threads`.
