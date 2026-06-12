# Research: sources/llvm-project/mlir/test/lib/Dialect/XeGPU/TestXeGPUTransforms.cpp

## Purpose
This file registers test passes for XeGPU unrolling, layout recovery, subgroup distribution, subgroup-to-workitem conversion, layout propagation/conflict resolution, function-body movement into warp ops, and array-length optimization. It provides isolated entry points for validating XeGPU transform utilities.

## Important APIs/Data Structures
- Passes operate on `gpu::GPUModuleOp`.
- XeGPU APIs include `populateXeGPUUnrollPatterns`, `recoverTemporaryLayouts`, `populateXeGPUSubgroupDistributePatterns`, `populateXeGPUSgToWiDistributeTypeConversionAndLegality`, `populateXeGPUMoveFuncBodyToWarpOpPatterns`, `propagateLayouts`, `resolveLayoutConflicts`, and `populateXeGPUArrayLengthOptimizationPatterns`.
- `xegpu::UnrollOptions` supplies native-shape and unrolled-type callbacks for tensor descriptors, layout attributes, DPAS, and vector reductions.
- `TestStepOpPattern` is a `OneToNOpAdaptor` conversion pattern that rewrites workgroup-distributed `vector.step` through `xegpu::SliceAttr` coordinate computation.

## Control Flow
The unroll pass derives tile shapes from XeGPU op layouts or fixed DPAS shapes, computes replacement types, then applies XeGPU unroll patterns greedily. Layout recovery and conflict passes call the corresponding XeGPU utilities and signal failure on unsuccessful recovery or resolution. Distribution passes either apply greedy rewrite patterns or set up a type converter, materialization casts, legality, and partial conversion. Layout propagation parses `layout-kind` into `LayoutKind` before calling `propagateLayouts`.

## Dependencies
The file depends on Arith, GPU, Index, Math, MemRef, Vector, and XeGPU dialects; XeGPU transform/layout utility headers; dialect conversion; greedy rewriting; pass manager support; and LLVM raw streams.

## Integration Points
`registerTestXeGPULowerings()` registers `test-xegpu-*` passes for test tools. The passes are tied to XeGPU dialect layout attributes and GPU module structure, making them direct test adapters for XeGPU transform APIs.

## Risks
Several paths intentionally ignore `applyPartialConversion` or greedy failures, so a test may need FileCheck output to catch missed rewrites. Layout-derived shape logic is sensitive to `LayoutAttr`, `SliceAttr`, and temporary layout naming conventions. The experimental subgroup-to-workitem path depends on unrealized casts for materialization and may leave casts if downstream cleanup is absent.

## Test/Build Signals
Expected signals include successful registration of all XeGPU test passes, lit tests demonstrating layout recovery/distribution rewrites, pass failure for invalid layout-kind or unrecoverable layouts, and clean linkage against XeGPU transform libraries.
