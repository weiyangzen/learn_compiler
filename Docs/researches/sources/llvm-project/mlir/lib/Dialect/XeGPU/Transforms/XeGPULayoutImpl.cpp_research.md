# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/Transforms/XeGPULayoutImpl.cpp

## Purpose

This file implements shared XeGPU layout utilities used by layout propagation, blocking, and peephole optimization. It provides routines for removing or recovering layout attributes, inferring producer layouts from consumer/result layouts for non-anchor vector operations, and constructing anchor layouts for XeGPU memory, matrix, reduction, DPAS, and DPAS_MX operations.

The file is the main semantic bridge between high-level layout requirements and concrete `xegpu::DistributeLayoutAttr` forms such as `LayoutAttr` and `SliceAttr`.

## Important APIs/data structures

- `xegpu::dropSgLayoutAndDataOnAttrs` and `xegpu::dropInstDataOnAttrs`: copy operation attributes while removing selected layout components.
- `xegpu::recoverTemporaryLayouts`: walks functions and GPU functions backward to recover temporary operand/result layouts from use points, including across region branch operations.
- `xegpu::removeLayoutAttr`, `removeLayoutAttrs`, and `removeTemporaryLayoutAttrs`: cleanup helpers for per-operand/per-result layout metadata.
- Inference helpers: `inferBroadcastSourceLayout`, `inferMultiReductionSourceLayout`, `inferReductionSourceLayout`, `inferTransposeSourceLayout`, `inferBitCastSourceLayout`, `inferInterleaveSourceLayout`, `inferDeinterleaveSourceLayout`, `inferInsertStridedSliceSourceLayout`, `inferInsertSourceLayout`, `inferExtractSourceLayout`, `inferShapeCastSourceLayout`, and `inferMaskOffsetLayoutForScatterIO`.
- Result/anchor setup helpers: `setupMultiReductionResultLayout`, `setupReductionResultLayout`, `setupBitCastResultLayout`, `setupInterleaveResultLayout`, `setupInsertStridedSliceResultLayout`, `setupLoadGatherAnchorLayout`, `setupLoadMatrixAnchorLayout`, `setupStoreScatterAnchorLayout`, `setupStoreMatrixAnchorLayout`, `setupDpasLayout`, and `setupDpasMxLayout`.
- `xegpu::inferSourceLayoutFromResultForNonAnchorOp`: central dispatch for deriving operand layouts from a non-anchor operation result layout.
- `xegpu::getConsumerLayoutAt`: retrieves declared anchor operand layout or derives a non-anchor operand consumer layout.

## Control Flow

Layout recovery starts by stripping temporary layout attributes, then walking each `func.func` and `gpu.func` body in reverse topological order. Regular operations propagate result layout requirements from uses back to vector/tensor descriptor operands. Region branch ops propagate layouts from region arguments to init operands, while region terminators propagate parent result and sibling region argument layouts to yield operands.

The inference helpers generally operate backward from a result or consumer layout to a source layout. Broadcast marks unit expanded dimensions; reductions unwrap or construct `SliceAttr`; transpose reorders dimensions; bitcast/interleave/deinterleave adjust innermost data sizes according to element width or shape doubling/halving; shape cast handles unit expansion, split-dimension expansion, and collapse-to-innermost cases.

Anchor setup computes concrete layouts from operation type, layout kind, target uArch capabilities, shape divisibility, subgroup size, packing format, chunk size, and optional consumer layout. DPAS layout setup computes compatible A/B/C-D layouts, optionally selecting subgroup layouts balanced across the workgroup and aligned with consumer layouts. DPAS_MX extends this with scale layout derivation from corresponding matrix operand layouts.

## Dependencies

The implementation uses XeGPU IR types and attributes, func and GPU dialect operations, vector operations, SCF/control-flow interfaces, dialect conversion support, indexing utilities, and target uArch instruction interfaces. It depends on XeGPU utility functions such as shape-ratio computation, default layout accessors, and chip/uArch lookup.

This file is included by other transform implementations through `mlir/Dialect/XeGPU/Transforms/XeGPULayoutImpl.h`, making it a shared implementation layer rather than a standalone pass.

## Integration Points

- `XeGPUPropagateLayout.cpp` calls the setup and inference routines to assign layouts during dataflow propagation.
- `XeGPUBlocking.cpp` calls temporary layout recovery and layout-dropping utilities before and after unrolling.
- `XeGPUPeepHoleOptimizer.cpp` uses temporary layout cleanup and relies on these layout semantics when creating replacement operations.
- Anchor ops implementing `xegpu::AnchorLayoutInterface` use layouts created here as their operation attributes.
- Tensor descriptor layout recovery mutates `xegpu::TensorDescType` directly, while vector layout recovery uses per-result or temporary layout attributes.

## Risks

- Many helpers assume exact divisibility of shapes, valid ranks, and compatible layout vector sizes; several paths assert rather than gracefully failing.
- `inferShapeCastSourceLayout` supports only a fixed set of shape-cast patterns and ends in `llvm_unreachable` for unsupported cases.
- Region layout recovery depends on use-point uniqueness and absence of conflicting uses, as documented in the file comments.
- Subgroup layout selection for DPAS and stores depends on known GPU block size and uArch support; missing target metadata can prevent layout assignment.
- The file has duplicated conceptual logic with propagation code, such as valid subgroup layout enumeration, which can drift if one copy is changed.

## Test/build signals

The helpers are indirectly exercised by XeGPU layout propagation, blocking, and peephole tests. Relevant visible tests include `sources/llvm-project/mlir/test/Dialect/XeGPU/propagate-layout.mlir`, `propagate-layout-inst-data.mlir`, `propagate-layout-subgroup.mlir`, `xegpu-blocking.mlir`, and `peephole-optimize.mlir`. Build signals are compilation of the XeGPU transforms library and all callers of `XeGPULayoutImpl.h`. Strong test coverage should include broadcasts, reductions, bitcasts, interleave/deinterleave, shape casts, region-carried tensor descriptors, DPAS/DPAS_MX, and both lane/inst/subgroup layout kinds.
