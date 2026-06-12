# Research: sources/llvm-project/mlir/test/lib/Pass/TestVulkanRunnerPipeline.cpp

## Purpose
This file registers a Vulkan runner test pipeline that lowers host code to LLVM and device code to serialized Vulkan SPIR-V binaries.

## Important APIs/Data Structures
- `VulkanRunnerPipelineOptions` exposes `spirv-webgpu-prepare`.
- `buildTestVulkanRunnerPipeline` composes GPU outlining, memref alias folding, target attachment, test SPIR-V conversion, SPIR-V ABI/VCE preparation, binary serialization, MemRef-to-LLVM, C wrapper requests, GPU-to-LLVM conversion, and unrealized cast reconciliation.
- It calls the local factory `test::createTestConvertToSPIRVPass`.

## Control Flow
The pipeline outlines kernels, folds memref aliases, attaches a Vulkan SPIR-V v1.0 Shader target with storage-buffer extension, clones/nests converted SPIR-V modules via the test conversion pass, lowers nested SPIR-V ABI metadata and capabilities, optionally prepares for WebGPU, serializes GPU modules to binaries, lowers host-side memrefs/functions/GPU constructs to LLVM, and reconciles casts.

## Dependencies
The file depends on GPU common/conversion passes, GPU-to-SPIR-V passes, MemRef-to-LLVM, ReconcileUnrealizedCasts, Func/GPU/SPIR-V dialects, LLVM request wrapper transform, MemRef transforms, pass manager, and pass options.

## Integration Points
`registerTestVulkanRunnerPipeline()` registers `test-vulkan-runner-pipeline` for Vulkan runner lit tests. It integrates with `TestConvertToSPIRVPass.cpp` through a test-only factory declaration.

## Risks
Calling convention options are tuned for `VulkanRuntimeWrappers.cpp`; changing them can break runner ABI. Device binary creation depends on the nested `gpu.module`/`spirv.module` layout produced by the test conversion pass.

## Test/Build Signals
Signals include successful pipeline parsing, generated GPU binaries, optional WebGPU preparation when requested, and final host LLVM dialect IR with reconciled casts.
