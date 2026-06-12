# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/Transforms/XeGPUSubgroupDistribute.cpp

## Purpose

`XeGPUSubgroupDistribute.cpp` implements the non-experimental XeGPU subgroup distribution pass. It wraps GPU function bodies in `gpu.warp_execute_on_lane_0`, lets MLIR's warp/vector distribution infrastructure distribute values across lanes, and applies XeGPU-specific distribution patterns for descriptors, memory operations, DPAS, matrix ops, vector operations, reductions, and layout conversions.

The file bridges subgroup-level XeGPU IR with SIMT/workitem-level IR by moving operations across the warp boundary and reconciling vector and tensor descriptor type mismatches introduced by generic warp distribution.

## Important APIs/data structures

- `XeGPUSubgroupDistributePass` is the generated pass entry point.
- `populateXeGPUSubgroupDistributePatterns(RewritePatternSet &)` registers the XeGPU warp distribution patterns.
- `populateXeGPUMoveFuncBodyToWarpOpPatterns(RewritePatternSet &)` registers the initial function-body wrapping pattern.
- `MoveFuncBodyToWarpOp` rewrites a `gpu::GPUFuncOp` so the original body is inside `gpu.warp_execute_on_lane_0`.
- `resolveDistributedTy(...)` reconciles vector mismatches with `vector.shape_cast` and tensor descriptor mismatches with marked `UnrealizedConversionCastOp`.
- `resolveSIMTTypeMismatch` is an internal attribute used to identify unrealized casts inserted specifically for SIMT type repair.
- `PatternHierarchy` gives XeGPU patterns regular or above-regular benefits when they must override generic vector distribution.

The distribution patterns include:

- `CreateNdDescDistribution`, `LoadNdDistribution`, `StoreNdDistribution`, `PrefetchNdDistribution`.
- `DpasDistribution`, `ConvertLayoutDistribution`.
- `LoadMatrixDistribution`, `StoreMatrixDistribution`.
- Generic load/store and pointer helper patterns: `LoadDistribution`, `StoreDistribution`, `MemrefExtractAlignedPointerAsIndexDistribution`.
- Vector patterns for multi-reduction, broadcast, shape cast, strided slice extract/insert, bitcast, transpose, step slicing, and sinking uniform ops.
- `GpuBarrierDistribution` to move barriers through the warp distribution structure.

## Control Flow

The pass first calls `xegpu::recoverTemporaryLayouts(op)`. It then applies `MoveFuncBodyToWarpOp`, which creates a new `gpu.func` with the same signature and attributes, inserts a `gpu.lane_id`, wraps the original body in `gpu.warp_execute_on_lane_0` using the target uArch subgroup size, replaces the original `gpu.return` with `gpu.yield`, and returns the warp results from the new function. After wrapping, `vector::moveScalarUniformCode` is run on each warp op so scalar uniform computations such as index ops and constants are hoisted out.

Next, the pass builds a pattern set from `populateXeGPUSubgroupDistributePatterns`. It supplies a `distributionFn` to generic vector distribution patterns. That function inspects the `xegpu::DistributeLayoutAttr` on vector values, finds dimensions whose lane layout is greater than one and evenly divides the vector shape, and returns an affine map targeting those distributed dimensions. A placeholder `shuffleFn` is present but unused. The pass also registers `vector::populateDistributeReduction` with `xegpu::subgroupReduction` and `vector::populatePropagateWarpVectorDistributionPatterns`.

After greedy distribution, the pass checks for nontrivially live `gpu.warp_execute_on_lane_0` operations. If any remain, cleanup is skipped to avoid breaking partially distributed IR. If no live warp ops remain, it removes marked SIMT mismatch casts by updating tensor descriptor block argument/result types where possible and replacing layout-to-layoutless descriptor casts. It then strips temporary layout attributes.

Representative pattern behavior:

- `CreateNdDescDistribution` moves descriptor operands through the warp boundary and recreates a layout-free descriptor outside the warp.
- `LoadNdDistribution` only sinks loads that feed the warp yield and are the last body op, preserving barrier ordering. It moves load operands out, drops descriptor layout, applies packed/transpose requirements, and repairs result type mismatches.
- `StoreNdDistribution` extracts store operands and offsets through warp returns, creates a workitem store outside the warp, and drops layout attributes.
- `DpasDistribution` moves DPAS operands through the warp boundary, distributes A/B/C vector types according to lane layouts, creates a layout-free DPAS outside, and reconciles expected types.
- `VectorMultiReductionDistribution` handles distributed reductions, including cases requiring subgroup shuffles and accumulator handling.
- Slice/broadcast/shape/bitcast/transpose patterns override generic behavior when XeGPU layout semantics require custom shape or offset adjustment.

## Dependencies

The file depends on MLIR Affine utilities, GPU IR and GPU distribution utilities, Index, MemRef, Vector IR and vector distribution transforms, XeGPU IR/transforms/layout/utils, Xe2 uArch data, dialect conversion, greedy pattern rewriting, and inlining utilities.

It is built as part of `MLIRXeGPUTransforms`, which links `MLIRGPUUtils`, `MLIRVectorTransforms`, `MLIRXeGPUDialect`, and `MLIRXeGPUUtils`. The source includes generated pass declarations from `Passes.h.inc`.

## Integration Points

- Integrates directly with `gpu.warp_execute_on_lane_0` and MLIR's vector warp distribution pipeline.
- Consumes target uArch information to set subgroup size and choose load transpose behavior.
- Consumes recovered XeGPU temporary layouts and layout attributes to decide vector distribution maps, descriptor layout dropping, and operation-specific expected types.
- Produces workitem-level XeGPU ops outside warp regions when distribution succeeds.
- Coordinates with generic vector distribution by registering XeGPU-specific patterns with higher benefits for cases where generic vector behavior is insufficient.

## Risks

- The initial wrapping pattern assumes a single-block `gpu.func` with a `gpu.return` terminator and a target attribute that maps to a known uArch.
- Comments note assumptions that there are no layout conflicts and that existing operand layout attributes are ignored during the initial layout recovery step.
- Some patterns are order-sensitive. For example, `LoadNdDistribution` requires the load to be the final operation before `gpu.yield` so barrier semantics are not accidentally crossed.
- SIMT type mismatch cleanup is intentionally skipped if live warp ops remain; partially distributed IR may retain marked unrealized casts.
- Type reconciliation for tensor descriptors relies on `UnrealizedConversionCastOp` and block argument/result mutation, which is powerful but fragile if loop or region invariants change.
- Pattern priority matters because this pass mixes XeGPU custom distribution with generic vector distribution.
- Unsupported or non-divisible layout/vector shape combinations lead to no rewrite rather than automatic fallback.

## Test/build signals

- Compile coverage comes from the `MLIRXeGPUTransforms` library entry for `XeGPUSubgroupDistribute.cpp`.
- Pass tests should verify the staged flow: body wrapping in `gpu.warp_execute_on_lane_0`, scalar uniform hoisting, operation sinking/lifting across the warp boundary, removal of warp ops after full distribution, and cleanup of marked SIMT mismatch casts.
- Useful FileCheck signals include expected `gpu.lane_id`, correct warp subgroup size, absence of layout attributes on final XeGPU ops, expected `vector.shape_cast` type repairs, and no remaining nontrivial `gpu.warp_execute_on_lane_0` for fully handled cases.
- Negative tests should cover missing target attributes, multi-block functions, unsupported layouts, load/barrier ordering cases, and partially distributed IR where cleanup must not run.
