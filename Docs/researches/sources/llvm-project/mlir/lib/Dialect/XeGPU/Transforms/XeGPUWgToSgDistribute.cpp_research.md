# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/Transforms/XeGPUWgToSgDistribute.cpp

## Purpose
This file implements the XeGPU workgroup-to-subgroup distribution pass. It rewrites XeGPU, vector, arith, math, and SCF-carried vector values from workgroup-level layouts into one-to-N subgroup-level values, dropping subgroup layout/data fields once they have been materialized in the IR. The pass is a bridge between high-level XeGPU workgroup semantics and subgroup/lane-level operations that later lowering stages can map to GPU execution.

## Important APIs/data structures
- `populateXeGPUWgToSgDistributePatterns(RewritePatternSet &patterns)` registers all conversion patterns used by the pass.
- `XeGPUWgToSgDistributePass::runOnOperation()` drives temporary layout recovery, SCF structural type conversion, dialect conversion, and temporary layout cleanup.
- `getSgShapeAndCount(shape, layout)` computes subgroup vector/descriptor shape and the number of subgroup-distributed values for a workgroup shape.
- `genOffsetsList(...)` computes subgroup-relative offsets for `load_nd`, `store_nd`, `prefetch_nd`, `load_matrix`, and `store_matrix`, including optional `sg_id_range` handling.
- Pattern structs such as `WgToSgCreateNdOp`, `WgToSgLoadNdOp`, `WgToSgDpasOp`, `WgToSgConvertLayoutOp`, `WgToSgMultiDimReductionOp`, and vector operation patterns implement the rewrite surface.
- The pass relies on `xegpu::DistributeLayoutAttr`, `xegpu::LayoutAttr`, `xegpu::SliceAttr`, `TensorDescType`, `MemDescType`, and temporary layout attributes attached to operands/results.

## Control Flow
The pass first calls `recoverTemporaryLayouts`; failure stops the pass. It records preexisting `UnrealizedConversionCastOp`s so only newly introduced casts are made illegal later. Step 1 converts SCF-carried vector types through tensor encodings using a `TypeConverter` so loop/if/while iter args can be split into multiple subgroup vectors. Step 2 builds a second conversion with a `TensorDescType` one-to-N conversion, dynamic legality rules for XeGPU/vector/arith/math ops, and SCF structural conversion patterns. `applyPartialConversion` then runs all registered patterns.

Core rewrite flow is layout driven. Descriptor and matrix memory operations compute subgroup coordinates from `gpu.subgroup_id`, add them to original offsets, emit subgroup operations, and erase or replace the original workgroup op. DPAS and DPAS-MX form the Cartesian product of distributed A/B operands and map accumulators/scales by index. Elementwise, broadcast, bitcast, interleave, deinterleave, transpose, shape_cast, mask, and step operations clone the operation at subgroup result types. `convert_layout` has a fast path when subgroup layouts are compatible and an SLM path with `memref.alloca`, `xegpu.create_mem_desc`, subgroup stores, a `gpu.barrier`, subgroup loads, and final conversion.

Multi-dimensional reductions first perform local subgroup reductions with neutral accumulators. If reduction dimensions do not require cross-subgroup participation, the local result is combined with the original accumulator. Otherwise the pass stores partial reductions into SLM, barriers, reloads a shape containing all subgroup participants for the reduction dimensions, reduces again, and adds per-result accumulators.

## Dependencies
The file includes MLIR affine, arith, GPU, index, math, memref, SCF, vector, XeGPU IR/transform/layout/utils, and dialect-conversion infrastructure. It depends heavily on helper APIs from `XeGPUUtils.cpp` for layout recovery, temporary layout access, SCF structural conversion, offset arithmetic, neutral reduction values, and layout cleanup.

## Integration Points
The pass is generated through `GEN_PASS_DEF_XEGPUWGTOSGDISTRIBUTE` and the XeGPU pass header. It integrates with MLIR dialect conversion, SCF structural conversion, XeGPU layout attributes, `gpu.subgroup_id`, `gpu.barrier`, and vector/arith rewrite semantics. It produces subgroup-level XeGPU IR expected by later XeGPU/GPU lowering and legalization passes.

## Risks
The conversion assumes layout metadata is available and coherent; missing or stale temporary layouts can make ops legal too early or fail conversion. Several patterns are specialized: non-splat `arith.constant` only supports index-typed 1D/2D affine-stride constants, reductions require `SliceAttr`, and shape casts only handle supported expansions. SLM paths rely on byte-size calculations from element bit widths and address-space 3 allocation. `UnrealizedConversionCastOp` forwarding has a TODO noting N:1 forwarding may be unsafe outside the intended SCF materialization context. Range attributes must match layout subgroup counts exactly.

## Test/build signals
Build coverage comes through the XeGPU transform library that includes this file and the generated pass declarations. Useful tests should cover descriptor distribution, `sg_id_range`, DPAS/DPAS-MX operand cartesian expansion, compatible and SLM `convert_layout`, reductions with and without cross-subgroup reduction, SCF loop-carried vectors, gather/scatter chunk layouts, and failure cases for unsupported constants/layouts. Runtime-independent lit tests can validate rewritten IR shapes, dropped subgroup layout fields, inserted barriers, and cleanup of temporary layout attributes.
