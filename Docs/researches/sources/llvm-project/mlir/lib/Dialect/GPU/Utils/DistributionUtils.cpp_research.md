# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Utils/DistributionUtils.cpp

## Purpose
Implements helper methods for GPU warp distribution patterns, especially moving regions between `gpu.warp_execute_on_lane_0` operations and deriving per-lane distributed indices.

## Important APIs/data structures
Methods belong to `WarpDistributionPattern`: `moveRegionToNewWarpOpAndReplaceReturns`, `moveRegionToNewWarpOpAndAppendReturns`, `getWarpResult`, and `delinearizeLaneId`. They use `WarpExecuteOnLane0Op`, `gpu::YieldOp`, `RewriterBase`, affine apply builders, and dense maps.

## Control Flow
Region-moving helpers create a replacement warp op, inline the old region, erase the new placeholder block, modify yielded values, and replace old results as needed. `getWarpResult` finds live yielded values whose defining op matches a predicate. `delinearizeLaneId` validates shape ratios against warp size and emits affine modulo/floordiv expressions.

## Dependencies
Depends on GPU utilities headers, Affine ops, Arith constants, MLIR values, LLVM dense maps/STL helpers, and numeric product utilities.

## Integration Points
Used by rewrite patterns that distribute vector or tensor work across lanes inside GPU warp-execute regions.

## Risks
The code assumes single-block warp regions after movement. Shape ratios must divide exactly and their product must match warp size. Incorrect result replacement can leave users connected to the wrong yielded value.

## Test/build signals
Tests should cover appending duplicate and new yields, result replacement, predicate-based yield discovery, identity distribution, valid/invalid delinearization shapes, and affine expression generation.
