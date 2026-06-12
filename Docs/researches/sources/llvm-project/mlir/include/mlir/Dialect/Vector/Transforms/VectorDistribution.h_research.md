# Research: sources/llvm-project/mlir/include/mlir/Dialect/Vector/Transforms/VectorDistribution.h

## Purpose
This header declares vector distribution rewrite entry points centered on `gpu::WarpExecuteOnLane0Op`. It exposes callbacks and pattern-population functions for lowering warp execution to SCF, distributing vector transfers/reductions across lanes, and moving uniform scalar code out of warp regions.

## Important APIs/Data Structures
`WarpExecuteOnLane0LoweringOptions` carries two user callbacks: `WarpAllocationFn` for temporary per-warp storage allocation and `WarpSynchronizationFn` for emitting warp synchronization. `DistributionMapFn` maps a value to an `AffineMap` used to decide how transfer writes or propagated vector values distribute. `WarpShuffleFromIdxFn` abstracts lane-to-lane value movement. `DistributedReductionFn` abstracts reduction of a distributed value by `CombiningKind` and reduction size.

## Control Flow
The file has no implementations, but its API implies a staged rewrite flow. Clients first configure allocation/synchronization or distribution callbacks, populate a `RewritePatternSet`, then let MLIR pattern application lower or propagate operations. Transfer write distribution is given a higher default benefit than general propagation, while transfer read propagation can be assigned the lowest benefit to preserve the intended order.

## Dependencies
The header depends on GPU dialect IR for `gpu::WarpExecuteOnLane0Op`, Vector dialect IR for vector operations and `CombiningKind`, and MLIR rewrite infrastructure via the forward-declared `RewritePatternSet`. It also depends on core MLIR entities such as `Value`, `Location`, `OpBuilder`, `Type`, `AffineMap`, and `PatternBenefit`.

## Integration Points
These declarations are used by vector-to-GPU distribution passes and transform pipelines that rewrite `gpu.warp_execute_on_lane_0` regions. The callback design lets target backends inject target-specific allocation, synchronization, shuffle, and distributed-reduction code while reusing generic vector distribution patterns.

## Risks
The comments note brittle ordering between transfer write distribution and transfer read propagation when dependencies are not modeled in SSA. Incorrect allocation callbacks can alias across concurrent warps. Incorrect shuffle or reduction callbacks can silently change lane ownership or reduction semantics.

## Test/Build Signals
Successful build requires the corresponding implementation to link definitions for all declared population functions. TableGen is not involved for this header. Behavioral tests should check warp lowering, transfer read/write propagation order, reduction distribution, callback invocation, and cases where patterns intentionally decline to distribute.
