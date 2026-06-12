# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/Transforms/XeGPUBlocking.cpp

## Purpose

This file implements the `xegpu-blocking` pass. The pass partitions XeGPU and vector operations that operate on large tensor descriptor or vector shapes into smaller native tiles described by XeGPU layout `inst_data`. The intent is to make each resulting operation match a hardware instruction shape while removing instruction-level layout metadata after blocking has materialized the tiling.

The pass also repairs artifacts introduced by SCF structural type conversion. In particular, it resolves `UnrealizedConversionCastOp` operations that emulate vector pack and unpack boundaries into explicit vector slice construction or extraction.

## Important APIs/data structures

- `XeGPUBlockingPass`: pass class generated from `XeGPUBlockingBase`.
- `getTileShape(OpOperand/OpResult)`: reads `xegpu::DistributeLayoutAttr` from operands or results and returns the effective `inst_data` tile shape when the layout is subgroup-level. If no `inst_data` is present, it falls back to the shaped value's full shape.
- `getTileShape(Operation *)`: op-specific tile shape selection for XeGPU memory ops, DPAS/DPAS_MX, `xegpu.convert_layout`, elementwise ops, and selected vector ops.
- `needsUnroll(Operation *)`: decides whether an operation should be handed to XeGPU/vector unroll patterns. It skips workgroup layouts, detects shaped operands/results whose native tile differs from the full shape, and forces processing for `xegpu.convert_layout` with target `inst_data`.
- `resolveUnrealizedConversionCastOp`: replaces N-to-1 casts with `xegpu::createVectorWithShapeFromValues` and 1-to-N casts with `xegpu::extractVectorsWithShapeFromValue`.
- `xegpu::UnrollOptions`: supplies the unroll filter, native shape callback, and type splitting callback.
- `TypeConverter`: rewrites `RankedTensorType` values encoded with XeGPU layout and `xegpu::TensorDescType` values into repeated vector/tensor-desc tile types for SCF structural conversion.

## Control Flow

`runOnOperation` first calls `xegpu::recoverTemporaryLayouts` so layouts inferred earlier, including through regions, are available on operands/results. It then configures a `TypeConverter` that preserves most types but expands ranked tensors and tensor descriptors according to `inst_data`, unless the layout is workgroup-level.

After SCF structural type conversion, the pass sets up unroll options. The filter delegates to `needsUnroll`, the native shape callback delegates to `getTileShape`, and unrolled result types become vectors or tensor descriptors with the tile shape and `inst_data` dropped. It then populates XeGPU unroll patterns and generic vector unroll patterns, applies them greedily, walks the IR to remove temporary operand attrs, convert temporary result attrs into final layout attrs where appropriate, drop leftover `inst_data`, and resolve unrealized conversion casts. A final empty greedy rewrite pass performs cleanup folding for intermediate insert/extract slices.

DPAS handling validates operand tile compatibility: A and B must be 2D, A's K tile must match B's K tile, C/acc must match `{A.M, B.N}`, and DPAS_MX scale operands must match the expected M/N dimensions and K-scale consistency.

## Dependencies

The pass depends on XeGPU IR, XeGPU transform helpers, layout utilities, and XeGPU utilities. It also uses vector unroll transformations, SCF structural type conversion helpers exposed through XeGPU utilities, dialect conversion, greedy pattern rewriting, loop-like interfaces, and MLIR/LLVM support utilities.

The critical local dependencies are `XeGPULayoutImpl` for temporary layout recovery and `dropInstDataOnAttrs`, and XeGPU unroll infrastructure for pattern population and tile-type computation.

## Integration Points

- Registered as the `xegpu-blocking` pass through generated pass definitions.
- Runs after layout propagation or any pass that has attached XeGPU distribute layouts with `inst_data`.
- Relies on `populateXeGPUUnrollPatterns` and `vector::populateVectorUnrollPatterns` to perform actual operation splitting.
- Cooperates with SCF by structurally converting region-carried tensor/vector-like values before unrolling.
- Produces IR where subgroup `inst_data` has been materialized into smaller operations and then removed from remaining layout attributes.

## Risks

- Tile shape inference is highly op-specific. New XeGPU or vector operations that carry layouts but are not included in `getTileShape(Operation *)` will not be blocked.
- Shape ratios are asserted to divide exactly; invalid or mismatched `inst_data` can trip assertions or cause conversion failure.
- Workgroup-level layouts are skipped, so mixing workgroup and subgroup layout expectations requires earlier/later passes to maintain consistency.
- DPAS_MX operand ordering is sensitive because optional accumulator and scale operands affect index calculations.
- `UnrealizedConversionCastOp` resolution only handles identical vector input/output element types and shapes; other conversion artifacts remain untouched.

## Test/build signals

Relevant tests are visible under `sources/llvm-project/mlir/test/Dialect/XeGPU/xegpu-blocking.mlir` and `xegpu-unroll-patterns.mlir`, with pass invocation through `mlir-opt --xegpu-blocking`. Build coverage comes from compiling the XeGPU transform library and generated pass declarations in `Passes.h.inc`. Behavioral confidence should include cases for SCF-carried tensor descriptors, DPAS/DPAS_MX tiling, `xegpu.convert_layout` with `inst_data`, and cleanup of temporary layout attributes.
