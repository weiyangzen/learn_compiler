# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Pipelines/GPUToNVVMPipeline.cpp

## Purpose

`GPUToNVVMPipeline.cpp` implements and registers the default sink pipeline for lowering GPU/NVGPU-oriented MLIR to NVVM, LLVM dialects, and a GPU binary object.

## Important APIs/data structures

- `GPUToNVVMPipelineOptions` controls cubin triple, chip, features, format, optimization level, command options, index bit width, bare-pointer calling conventions, and pattern rollback.
- `buildLowerToNVVMPassPipeline(OpPassManager &, const GPUToNVVMPipelineOptions &)` is the public builder.
- `registerGPUToNVVMPipeline()` registers the `gpu-lower-to-nvvm-pipeline` pass pipeline.
- `GpuNVVMAttachTargetOptions`, `ConvertGpuOpsToNVVMOpsOptions`, `GpuToLLVMConversionPassOptions`, and `GpuModuleToBinaryPassOptions` carry pass-specific options.

## Control Flow

The common phase lowers NVGPU to NVVM, outlines kernels, lowers vector and SCF control flow, converts NVVM and func ops to LLVM, expands strided memref metadata, attaches an NVVM compilation target, lowers affine, arith, and index ops to LLVM, then canonicalizes and CSEs. The nested GPU module phase converts GPU ops to NVVM, canonicalizes, CSEs, and reconciles casts inside `gpu.module`. The host post phase converts host GPU ops to LLVM runtime calls, emits GPU modules to binary using the requested cubin format, lowers math to LLVM, canonicalizes, CSEs, and reconciles casts.

## Dependencies

The file depends on MLIR conversion passes for affine, arith, func, GPU common, GPU-to-NVVM, index, math, NVGPU, NVVM-to-LLVM, SCF, vector-to-SCF, and unrealized-cast reconciliation. It also depends on GPU IR, GPU transforms, memref transforms, pass management, and generic transform passes.

## Integration Points

The pipeline is registered for command-line and programmatic use. It consumes `gpu.launch`/`gpu.module` payloads and produces host LLVM-compatible IR plus GPU binary objects through `gpu-module-to-binary`. It is the NVIDIA counterpart to the ROCDL and XeVM pipelines in the same directory.

## Risks

Pass order is important: NVGPU-to-NVVM runs before outlining, target attachment precedes module-to-binary, and Xe/ROCDL-specific conversions are absent. Bare-pointer calling convention options must stay consistent between kernel and host conversion. Index bit width affects both GPU and host conversions. If target triple/chip/features/options are invalid, binary emission can fail after most IR lowering has already happened.

## Test/build signals

Build signals are successful linkage of the NVVM pipeline and its pass factories. Test signals include pipeline registration under `gpu-lower-to-nvvm-pipeline`, successful lowering of representative `gpu.launch` and `gpu.module` inputs, correct target attributes from cubin options, and final IR with reconciled casts and generated GPU binary objects.

