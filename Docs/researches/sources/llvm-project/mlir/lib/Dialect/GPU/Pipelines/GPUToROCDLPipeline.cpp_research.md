# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Pipelines/GPUToROCDLPipeline.cpp

## Purpose

`GPUToROCDLPipeline.cpp` implements and registers the AMD GPU sink pipeline that lowers GPU and AMDGPU-flavored MLIR to ROCDL/LLVM and emits an AMDGCN binary object.

## Important APIs/data structures

- `GPUToROCDLPipelineOptions` carries target triple, chip, features, ABI version, binary format, optimization level, wave64 flag, command options, index bit width, and bare-pointer calling conventions.
- `buildLowerToROCDLPassPipeline(OpPassManager &, const GPUToROCDLPipelineOptions &)` is the public pipeline builder.
- `registerGPUToROCDLPipeline()` registers `gpu-lower-to-rocdl-pipeline`.
- `ConvertAMDGPUToROCDLPassOptions`, `GpuROCDLAttachTargetOptions`, `ConvertGpuOpsToROCDLOpsOptions`, `GpuToLLVMConversionPassOptions`, and `GpuModuleToBinaryPassOptions` pass target settings through the pipeline.

## Control Flow

The common phase first lowers AMDGPU dialect operations to ROCDL intrinsics while they may still be inside non-outlined `gpu.launch` bodies. It then outlines kernels, lowers vector and SCF control flow, converts funcs to LLVM, expands memref metadata, attaches a ROCDL target, lowers affine, arith, and index ops to LLVM, then canonicalizes and CSEs. The nested `gpu.module` phase converts GPU ops to ROCDL using HIP runtime lowering, canonicalizes, CSEs, and reconciles casts. The host phase converts GPU host ops to LLVM, converts GPU modules to binary using the requested format and command options, lowers math, canonicalizes, CSEs, and reconciles casts.

## Dependencies

The file depends on AMDGPU-to-ROCDL, affine, arith, func, GPU common, GPU-to-ROCDL, HIP runtime selection, index, math, SCF, vector-to-SCF, memref transforms, pass management, and generic canonicalization/CSE/reconcile passes.

## Integration Points

The pipeline is the AMD counterpart to the NVVM and XeVM lowering pipelines. It integrates GPU IR, AMDGPU dialect lowering, ROCDL target attachment, HIP runtime entry points for operations such as `gpu.printf`, and `gpu-module-to-binary` for AMDGCN object emission.

## Risks

The AMDGPU-to-ROCDL pass must run before kernel outlining to catch AMDGPU ops inside launch bodies. Chipset parsing and target options must match both AMDGPU conversion and ROCDL attachment. The pipeline hardcodes HIP runtime selection for GPU-to-ROCDL conversion, so alternate runtime expectations require changes. Wavefront size and ABI settings can affect generated code and binary compatibility.

## Test/build signals

Build signals are successful linkage of the ROCDL pipeline and AMDGPU conversion dependencies. Test signals include pipeline registration under `gpu-lower-to-rocdl-pipeline`, successful AMDGPU op conversion before outlining, ROCDL target attributes carrying triple/chip/features/ABI/wave64 settings, HIP runtime calls where expected, and final binary emission through `gpu-module-to-binary`.

