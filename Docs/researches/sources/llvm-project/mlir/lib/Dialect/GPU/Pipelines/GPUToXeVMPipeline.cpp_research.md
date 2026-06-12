# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Pipelines/GPUToXeVMPipeline.cpp

## Purpose

`GPUToXeVMPipeline.cpp` implements and registers the default sink pipeline for lowering GPU and XeGPU IR to XeVM/LLVM and producing a GPU binary object for Intel-style Xe targets.

## Important APIs/data structures

- `GPUToXeVMPipelineOptions` controls XeVM module matching, zebin triple/chip, binary format, optimization and command options, XeGPU op level, 64-bit index selection, bare-pointer calling conventions, and unsupported floating-point legalization settings.
- `buildLowerToXeVMPassPipeline(OpPassManager &, const GPUToXeVMPipelineOptions &)` is the public builder.
- `registerGPUToXeVMPipeline()` registers `gpu-lower-to-xevm-pipeline`.
- `GpuXeVMAttachTargetOptions`, `XeGPUPropagateLayoutOptions`, `ConvertXeGPUToXeVMPassOptions`, `ConvertGpuOpsToLLVMSPVOpsOptions`, math/arithmetic float-legalization options, and `GpuModuleToBinaryPassOptions` carry pipeline state.

## Control Flow

The pre-GPU common phase CSEs, lowers vectors to SCF, attaches a XeVM target using module matcher/triple/chip/options, lowers affine, and rewrites GPU async regions in functions. The nested GPU module phase optionally handles XeGPU workgroup-level distribution into subgroup and instruction layouts, then subgroup/workgroup lowering into lane layouts, peephole optimization, work-item distribution, LICM, and vector linearization. It then lowers math to XeVM, XeGPU to XeVM, GPU ops to LLVM-SPIR-V-style ops, legalizes unsupported floating-point math/arith, CSEs, and reconciles casts. The post phase lowers SCF, expands memref metadata, lowers host GPU ops to LLVM, lowers affine/vector/generic ops to LLVM, reconciles casts, canonicalizes/CSEs GPU modules, converts XeVM to LLVM immediately before binary emission, and runs `gpu-module-to-binary`.

## Dependencies

The file depends on affine, GPU common, Math-to-XeVM, generic conversion passes, SCF, vector, XeGPU-to-XeVM, XeVM-to-LLVM, arith and math transforms, func, GPU IR/transforms, LLVM request-wrapper transforms, memref transforms, XeGPU transforms, pass management, XeVM target support, and generic transforms.

## Integration Points

The pipeline is the Xe counterpart to NVVM and ROCDL lowering. It expects XeGPU operations to already appear inside GPU code when used. It integrates target attachment, XeGPU layout/distribution transforms, XeVM conversion, host GPU-to-LLVM conversion, and final binary emission.

## Risks

The pipeline has more conditional structure than the NVVM/ROCDL variants. The `xegpuOpLevel` value changes whether workgroup and subgroup distribution passes run. XeVM-to-LLVM is explicitly required to be the last nested GPU module pass before binary emission. Unsupported floating-point legalization depends on option strings for source and target types. Index width must be kept consistent across XeGPU, GPU, and LLVM-SPIR-V-style conversions.

## Test/build signals

Build signals are successful linkage against XeGPU, XeVM, math, arith, and GPU common conversion libraries. Test signals include registration under `gpu-lower-to-xevm-pipeline`, correct pass sequences for `xegpuOpLevel` values, target attachment with zebin options, successful conversion of XeGPU/GPU/math/arith ops, final XeVM-to-LLVM before `gpu-module-to-binary`, and absence of unreconciled casts.

