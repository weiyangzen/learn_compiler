# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/Transforms/XeGPUSgToWiDistributeExperimental.cpp

## Purpose

`XeGPUSgToWiDistributeExperimental.cpp` implements an experimental subgroup-to-workitem distribution path for XeGPU IR using MLIR dialect conversion. It rewrites subgroup-level XeGPU/vector operations carrying temporary subgroup layout information into workitem-level operations with lane-local vector types, drops layout-bearing tensor descriptor types, and cleans up temporary conversion artifacts.

Unlike the warp-region distribution implementation in `XeGPUSubgroupDistribute.cpp`, this file primarily operates through `TypeConverter`, `ConversionTarget`, and `OpConversionPattern` rewrites over the existing operation graph. It depends on previously recovered temporary layout metadata and finishes by removing that temporary metadata from the operation being transformed.

## Important APIs/data structures

- `XeGPUSgToWiDistributeExperimentalPass` is the pass entry point generated from `XeGPUSgToWiDistributeExperimentalBase`.
- `populateXeGPUSgToWiDistributeTypeConversions(TypeConverter &)` defines type conversion rules for non-XeGPU types, `xegpu::TensorDescType`, and `VectorType` values with subgroup `DistributeLayoutAttr`.
- `populateXeGPUSgToWiDistributeTypeConversionAndLegality(...)` registers dynamic legality and all conversion patterns.
- `castValueTo(...)` reconciles converted vector values with expected vector types, using `vector.shape_cast` when element counts match and `UnrealizedConversionCastOp` otherwise.
- `isValidSubgroupMultiReductionOp(...)` and `isReductionLaneLocal(...)` classify `vector::MultiDimReductionOp` cases.
- `getDistributedDims(...)` compares original and distributed vector shapes to find dimensions affected by lane distribution.
- `xegpu::DistributeLayoutAttr`, `xegpu::LayoutAttr`, `xegpu::TensorDescType`, and temporary layout attributes are the core data structures controlling distribution.
- Architecture support is queried through `getUArch(xegpu::getChipStr(op).value_or(""))`, including packed/transpose requirements and DPAS bit-width constraints.

The main conversion patterns cover:

- XeGPU memory and descriptor ops: `SgToWiCreateNdDesc`, `SgToWiLoadNd`, `SgToWiStoreNd`, `SgToWiPrefetchNd`, `SgToWiLoadGather`, `SgToWiStoreScatter`, `SgToWiLoadMatrix`, `SgToWiStoreMatrix`.
- XeGPU compute/layout ops: `SgToWiDpas`, `SgToWiDpasMx`, `SgToWiConvertLayout`.
- Vector and arithmetic ops: `SgToWiElementWise`, `SgToWiArithConstant`, `SgToWiVectorReduction`, `SgToWiMultiDimReduction`, `SgToWiVectorTranspose`, `SgToWiVectorBitcast`, `SgToWiVectorStep`, `SgToWiVectorShapeCast`, `SgToWiBroadcast`, `SgToWiCreateMask`, extract/insert slice patterns, `SgToWiVectorInterleave`, and `SgToWiVectorDeinterleave`.

## Control Flow

The pass starts by calling `xegpu::recoverTemporaryLayouts(root)`. If layout recovery fails, the pass fails immediately because later conversions depend on layout annotations being available on operands/results.

It then records pre-existing `UnrealizedConversionCastOp`s so that later cleanup only touches casts introduced by this pass. A local materializer creates new `UnrealizedConversionCastOp`s for source and target materialization during structural conversion.

The pass performs partial conversion with:

- SCF structural type conversions via `scf::populateSCFStructuralTypeConversionsAndLegality`.
- XeGPU/vector-specific type conversion and dynamic legality from `populateXeGPUSgToWiDistributeTypeConversionAndLegality`.
- `UnrealizedConversionCastOp` marked legal to allow intermediate IR repair.

After conversion, it searches for redundant chains of new unrealized casts where an SG vector is materialized from a WI vector and then back to another vector shape with the same element count. These chains are replaced with `vector.shape_cast`. Dead newly inserted unrealized casts are then erased in a fixed-point loop. Finally, `xegpu::removeTemporaryLayoutAttrs(getOperation())` strips temporary layout metadata.

Important rewrite flow examples:

- `SgToWiLoadNd` checks that the op anchor layout matches the tensor descriptor layout, computes the hardware-supported WI load result type from the descriptor, computes the expected lane-layout type, emits a layout-free `xegpu.load_nd`, sets packed/transpose bits as required by layout and target uArch, and casts to the expected distributed type.
- `SgToWiStoreNd` validates descriptor/value/anchor layout agreement, casts the distributed store value to the supported descriptor-based type, and emits a layout-free `xegpu.store_nd`.
- `SgToWiDpas` and `SgToWiDpasMx` compute supported 1D operand/result types from operand layouts, validate packed bit widths against uArch instruction requirements, create layout-free DPAS ops, and cast results back to the lane-layout distributed result shape.
- Gather/scatter rewrites flatten distributed payload, offsets, and masks to 1D where required by the XeGPU op form, while preserving chunk size and cache hint attributes.
- Matrix load/store rewrites either keep subgroup block IO coordinates or compute per-lane coordinates through `layout.computeDistributedCoords`, then replace constant offsets with dynamic offset operands.
- Reduction rewrites use `xegpu::subgroupReduction`, `xegpu::lowerToVectorReductions`, or `xegpu::lowerCrossLaneReductionToShuffles` depending on scalar result, lane-local reduction, or cross-lane reduction.

## Dependencies

This source includes MLIR GPU, Index, Math, MemRef, SCF transform, Vector, XeGPU IR/transform/utils, and Xe2 uArch headers. It uses dialect conversion (`TypeConverter`, `ConversionTarget`, `OpConversionPattern`, `ConversionPatternRewriter`), vector operations, arithmetic ops, GPU lane IDs, and XeGPU layout helpers from `XeGPULayoutImpl.h` and `XeGPUUtils.h`.

The local CMake target `MLIRXeGPUTransforms` lists this file and links the needed dialect/utility libraries, including `MLIRGPUDialect`, `MLIRVectorTransforms`, `MLIRXeGPUDialect`, and `MLIRXeGPUUtils`.

## Integration Points

- Exposes population functions used by pass pipelines or tests that want only the conversion/legality pieces.
- Consumes temporary layout information produced by earlier XeGPU layout propagation/distribution setup.
- Produces layout-free, workitem-level XeGPU ops suitable for later vector linearization, XeGPU lowering, or target-specific lowering.
- Integrates with SCF structural conversions so loop-carried vector/tensor descriptor types can be rewritten consistently.
- Uses uArch metadata from target attributes; missing target information causes targeted match failures for operations whose lowering depends on subgroup size, transpose behavior, or packed DPAS format.

## Risks

- The implementation assumes layout metadata is recoverable and consistent. Conflicting tensor descriptor, value, and anchor layouts cause rewrites to fail.
- Several patterns intentionally support restricted cases, such as rank-1 `vector.reduction`, single-dimension distributed slice rewrites, unit leading dimensions for higher-rank gather/scatter, and single-reduction-dimension multidimensional reductions.
- `SgToWiElementWise` recreates generic elementwise operations by name and attributes; ops with unusual regions, multiple results, or nonstandard semantics are deliberately excluded.
- Some type mismatches are repaired with `UnrealizedConversionCastOp`, so cleanup correctness matters. Pre-existing casts are protected, but newly inserted casts can remain if they are still required.
- DPAS and DPAS-MX correctness depends on uArch instruction queries and packed bit-width validation.
- Matrix coordinate distribution depends on `layout.computeDistributedCoords`; failures there prevent rewriting.
- The pass applies partial conversion and ignores the result in one structural conversion block, relying on later cleanup and dynamic legality to stabilize IR. This makes failure modes more subtle than a single all-or-nothing conversion.

## Test/build signals

- Compile coverage is provided through the `MLIRXeGPUTransforms` dialect library, where this source is listed directly.
- Runtime/pass tests should cover successful distribution and match-failure paths for `load_nd`, `store_nd`, gather/scatter chunking, matrix block IO versus per-lane coordinate computation, DPAS packed width validation, reductions, masks, shape casts, extracts/inserts, and `convert_layout`.
- Useful FileCheck signals include absence of subgroup layout attributes after the pass, expected WI vector shapes, insertion of `vector.shape_cast` instead of redundant unrealized cast chains, and removal of temporary layout attributes.
- Negative tests should include missing target attributes, conflicting layouts, unsupported distributed slice dimensions, non-unit leading dimensions, and unsupported reduction ranks.
