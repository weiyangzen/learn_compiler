# Research: sources/llvm-project/mlir/lib/Dialect/XeGPU/Transforms/XeGPUPropagateLayout.cpp

## Purpose

This file implements the `xegpu-propagate-layout` pass and related public helpers for assigning XeGPU distribution layouts through an operation graph. It performs sparse backward dataflow from anchor operations and consumers to producers, then updates vector result attributes, tensor descriptor types, function signatures, and control-flow region interfaces. A final conflict-resolution step inserts `xegpu.convert_layout` operations or duplicates tensor descriptors when producers and consumers require different layouts.

The pass supports lane, instruction-data, and subgroup layout propagation modes.

## Important APIs/data structures

- `LayoutInfo`: lattice payload that stores an optional `xegpu::DistributeLayoutAttr`. Equality tracks only assigned versus unassigned state, and `meet` keeps the existing assigned layout or accepts the incoming one.
- `LayoutInfoLattice`: MLIR dataflow lattice wrapper for `LayoutInfo`.
- `LayoutInfoPropagation`: `SparseBackwardDataFlowAnalysis` that handles XeGPU anchors, vector transforms, reductions, broadcasts, shape casts, DPAS/DPAS_MX, load/store gather/scatter/matrix ops, and default propagation for other vector/tensor-desc operations.
- `RunLayoutInfoPropagation`: driver that loads baseline analyses, runs the solver, and optionally prints analysis results.
- `ResolveLayoutConflicts`: post-analysis resolver for tensor descriptor and vector consumer mismatches.
- `xegpu::propagateLayouts`: public helper that runs the analysis and materializes layouts into IR unless `printOnly` is set.
- `xegpu::resolveLayoutConflicts`: public helper wrapping conflict resolution.
- `XeGPUPropagateLayoutPass`: pass class generated from `XeGPUPropagateLayoutBase`.

## Control Flow

The pass removes temporary layout attributes, parses the `layout-kind` option into `Lane`, `InstData`, or `Subgroup`, then calls `xegpu::propagateLayouts`. The propagation driver runs a backward sparse dataflow analysis. Each specialized visitor either consumes existing anchor layout attributes or constructs required layouts using helpers from `XeGPULayoutImpl.cpp`, then propagates those requirements to operands.

Anchor visitors include DPAS, DPAS_MX, stores, loads, prefetch, gather/scatter, and matrix operations. Non-anchor vector visitors infer source layouts from result layouts for transpose, bitcast, interleave, deinterleave, multi-reduction, reduction, broadcast, shape cast, and insert-strided-slice. Default propagation forwards assigned result layouts to vector or tensor descriptor operands.

After analysis, `propagateLayouts` walks blocks in reverse and materializes layout assignments. Tensor descriptor results and block/function arguments get layout-bearing `TensorDescType` variants. Vector results get distribute layout attributes. Control-flow terminators update successor region inputs and region op results according to forwarding mappings. Function-like operations with standard `FunctionType` have argument types rewritten.

Finally, `resolveLayoutConflicts` scans uses. For vector operands, it compares producer layout with consumer layout and inserts `xegpu.convert_layout` if they differ. For tensor descriptor operands of anchor ops, it duplicates the defining `xegpu.create_nd_tdesc` with the expected layout and redirects the consumer operand.

## Dependencies

The implementation depends on MLIR dataflow framework classes, dead-code/baseline analyses, function/control-flow interfaces, GPU and memref dialects, vector IR, XeGPU IR, XeGPU layout utility functions, XeGPU uArch descriptions, and LLVM support utilities. It uses `XeGPULayoutImpl.cpp` heavily for layout setup and inference.

## Integration Points

- Registered as `xegpu-propagate-layout`.
- Exposes helper functions used by test passes and potentially by production pipelines.
- Feeds `XeGPUBlocking.cpp` by assigning `inst_data` or other layout attrs that blocking later consumes.
- Feeds `XeGPUPeepHoleOptimizer.cpp` by making lane layouts visible for transpose and reduction peepholes.
- Cooperates with `xegpu::AnchorLayoutInterface` to read and set operation-specific layout attributes.
- Integrates with region/control-flow operations through `RegionBranchOpInterface`, `RegionBranchTerminatorOpInterface`, and `LoopLikeOpInterface`.

## Risks

- The lattice intentionally ignores concrete layout differences once assigned, so conflicting demands are deferred to the explicit conflict-resolution phase rather than represented in the dataflow meet.
- Subgroup mode depends on known GPU block size and target uArch; missing metadata causes warnings or early returns and can leave layouts unset.
- Several visitor paths assert rank, shape, or layout validity, especially around reductions, DPAS, interleave/bitcast divisibility, and subgroup layout inference.
- Function signature rewriting is limited to standard `FunctionType`; other function-like operations are skipped to avoid corrupting nonstandard type representations.
- Tensor descriptor conflict resolution requires finding the original `xegpu.create_nd_tdesc`, including through loop init ties; unresolved descriptors cause failure.
- Scalar reduction results receive convert-layout anchors through `assignResultLayout`, which may introduce extra IR that must be canonicalized later.

## Test/build signals

Relevant visible tests include `sources/llvm-project/mlir/test/Dialect/XeGPU/propagate-layout.mlir`, `propagate-layout-inst-data.mlir`, `propagate-layout-subgroup.mlir`, and `xegpu-propagate-layout-invalid.mlir`. The test-only pass in `sources/llvm-project/mlir/test/lib/Dialect/XeGPU/TestXeGPUTransforms.cpp` invokes propagation helpers with explicit layout-kind options. Build coverage requires the MLIR dataflow framework, generated XeGPU pass definitions, and uArch interfaces to compile cleanly. Important regression areas are lane/inst/subgroup modes, DPAS and DPAS_MX anchors, region-carried tensor descriptors, function argument type updates, vector layout conflict conversion, and tensor descriptor duplication.
