# Research: sources/llvm-project/mlir/lib/Dialect/Vector/Transforms/VectorDistribute.cpp

## Purpose

`VectorDistribute.cpp` implements rewrite patterns for distributing vector computation across GPU warp lanes around `gpu.warp_execute_on_lane_0`. It moves operations across warp boundaries, rewrites reads/writes/reductions to per-lane vector shapes, lowers warp execution to `scf.if` plus temporary memory when requested, and hoists uniform scalar code out of warp regions.

## Important APIs/data structures

- Public pattern population APIs: `populateWarpExecuteOnLane0OpToScfForPattern`, `populateDistributeTransferWriteOpPatterns`, `populatePropagateWarpVectorDistributionPatterns`, and `populateDistributeReduction`.
- Utility API: `mlir::vector::moveScalarUniformCode(WarpExecuteOnLane0Op)`.
- Distribution helpers: `calculateImplicitMap`, `getDistributedDim`, `getDistributedType`, `getInnerRegionEscapingValues`, `cloneOpWithOperandsAndTypes`, and `DistributedLoadStoreHelper`.
- Pattern families: `WarpOpToScfIfPattern`, `WarpOpTransferWrite`, `WarpOpTransferRead`, `WarpOpElementwise`, `WarpOpConstant`, `WarpOpStep`, `WarpOpDeadResult`, `WarpOpForwardOperand`, `WarpOpBroadcast`, `WarpOpShapeCast`, mask creation patterns, insert/extract and strided-slice patterns, `WarpOpScfIfOp`, `WarpOpScfForOp`, and `WarpOpReduction`.
- Callback/configuration types: `DistributionMapFn`, `WarpShuffleFromIdxFn`, `DistributedReductionFn`, and `WarpExecuteOnLane0LoweringOptions`.

## Control Flow

The file models distribution by comparing the sequential vector type inside a warp op with the distributed result type visible outside. `calculateImplicitMap` records dimensions whose sizes changed, while `getDistributedType` divides selected vector dimensions by the warp size when legal.

`WarpOpToScfIfPattern` lowers a warp op into an `scf.if` guarded by `laneid == 0`. Values crossing into and out of the sequential region are stored into temporary buffers using the caller-provided allocation and synchronization callbacks. Vectors use transfer reads/writes with distributed offsets, and scalars use ordinary memref load/store.

The propagation patterns repeatedly pull distributable producers and consumers out of the warp region. Transfer reads and writes are cloned outside new warp ops and reindexed by lane id. Elementwise ops, broadcasts, splat constants, shape casts, masks, vector step, insert/extract operations, and strided slices are moved out when their semantics can be reconstructed per lane. `scf.if` and `scf.for` sinking create outer control-flow ops whose branches or loop bodies contain inner warp ops. Reduction distribution yields per-lane vector pieces and invokes a caller-provided distributed reduction function.

## Dependencies

The implementation depends on Affine, Arith, GPU, MemRef, SCF, UB, and Vector dialects; GPU distribution utilities; Vector distribution headers; side-effect interfaces; region utilities; affine expression builders; `SetVector` and `SmallBitVector`; and helper APIs from Vector transforms such as `moveRegionToNewWarpOpAndAppendReturns`, `moveRegionToNewWarpOpAndReplaceReturns`, `getWarpResult`, and `delinearizeLaneId`.

## Integration Points

The integration surface is the set of pattern population functions that accept caller-provided distribution maps, warp shuffle callbacks, reduction callbacks, and lowering options. The file integrates directly with `gpu.warp_execute_on_lane_0` semantics, GPU lane ids and warp sizes, transfer operations, SCF control flow, and the callback hooks supplied by the caller.

## Risks

Most patterns assume at most one distributed vector dimension or require distribution maps that are projections. Masked transfers with non-trivial permutation maps are intentionally rejected because element ownership would need to be materialized more precisely. Several extract/insert and strided-slice paths only support rank or full-distributed-dimension cases that avoid cross-lane communication. Region-moving patterns for `scf.if` and `scf.for` are structurally delicate because they must preserve result mappings, forwarded values, terminators, and uses inside moved bodies. Callback correctness is critical for temporary allocations, synchronization, warp shuffles, and reductions.

## Test/build signals

Build signals include successful compilation with GPU, SCF, Affine, MemRef, Vector, and side-effect interface dependencies. Test signals should include distribution of transfer reads/writes with index rewriting, dead-result cleanup, elementwise/broadcast/constant/step propagation, scalar and vector insert/extract cases, mask distribution, `scf.if` and `scf.for` sinking, reduction callbacks, and lowering to `scf.if` with required synchronization. Negative tests should verify rejection for unsupported rank, mask permutation, non-divisible shapes, multiple distributed dimensions, and unavailable lane-id delinearization.
