# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Transforms/SubgroupReduceLowering.cpp

## Purpose
Implements staged lowering patterns for `gpu.subgroup_reduce`: breaking large vectors down, scalarizing single-element vectors, lowering to generic shuffles, and lowering AMD scalar reductions to DPP/ROCDL operations.

## Important APIs/data structures
Important patterns include `BreakDownSubgroupReduce`, `ScalarizeSingleElementReduce`, `ScalarSubgroupReduceToShuffles`, `VectorSubgroupReduceToShuffles`, and `ScalarSubgroupReduceToDPP`. `ClusterInfo` models cluster stride, cluster size, and subgroup size. Public registration functions populate breakdown, shuffle, clustered-shuffle, DPP, and clustered-DPP patterns.

## Control Flow
Vector breakdown slices oversized vectors into smaller subgroup reductions and reinserts results. Shuffle lowering validates clustered/non-clustered mode, cluster shape, and shuffle bitwidth, packs values into native shuffle types, performs butterfly XOR shuffles, and combines lanes with `vector::makeArithReduction`. DPP lowering emits AMDGPU DPP, swizzle, permlane/readlane sequences depending on cluster size, subgroup size, and chipset.

## Dependencies
Depends on AMDGPU, ROCDL, Arith, GPU, GPU utils, Vector, type utilities, math extras, and chipset utilities.

## Integration Points
Used by target pipelines to progressively legalize `gpu.subgroup_reduce` before lowering GPU/AMDGPU/ROCDL operations. `gpu::convertReductionKind` connects GPU reduction modes to vector arithmetic reductions.

## Risks
Cluster validation assumes power-of-two verifier guarantees. DPP lowering is restricted to contiguous clusters and supported AMD chipset major versions. Vector packing requires shuffle bitwidth to divide element widths correctly.

## Test/build signals
Tests should cover scalar, vector, single-element vector, clustered and non-clustered paths, subgroup sizes 32 and 64, chipset-specific DPP paths, unsupported chip diagnostics, and reduction modes.
