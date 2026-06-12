# Research: sources/llvm-project/mlir/lib/Dialect/GPU/Pipelines/CMakeLists.txt

## Purpose

`CMakeLists.txt` defines the `MLIRGPUPipelines` dialect library that packages the GPU-to-NVVM, GPU-to-ROCDL, and GPU-to-XeVM lowering pipeline registration code.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRGPUPipelines ...)` declares the build target.
- Source files are `GPUToNVVMPipeline.cpp`, `GPUToROCDLPipeline.cpp`, and `GPUToXeVMPipeline.cpp`.
- `ADDITIONAL_HEADER_DIRS` points at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/GPU`.
- `LINK_LIBS PUBLIC` lists all public MLIR conversion, transform, dialect, and target-lowering libraries needed by the pipeline builders.

## Control Flow

CMake includes this file while configuring the GPU dialect libraries. It creates one library from the three pipeline implementation files and wires its public dependencies so downstream tools can register and run the lowering pipelines.

## Dependencies

The target links against memref, func, pass, transform, linalg transform, affine, AMDGPU-to-ROCDL, arith, func-to-LLVM, GPU-to-LLVM-SPIR-V, GPU-to-NVVM, GPU-to-ROCDL, index, math, NVGPU-to-NVVM, NVVM-to-LLVM, cast reconciliation, SCF, vector, XeGPU, XeGPU-to-XeVM, and XeVM-to-LLVM libraries.

## Integration Points

The library is consumed by MLIR tools and tests that need `gpu-lower-to-nvvm-pipeline`, `gpu-lower-to-rocdl-pipeline`, or `gpu-lower-to-xevm-pipeline` registration. Its public link set makes the pipeline source files' pass factory calls resolvable.

## Risks

Missing a link dependency causes unresolved symbols when a pipeline source adds or uses a pass factory. Over-linking increases build coupling but is common for pipeline bundles. The CMake file must remain synchronized with the pass sequence implemented by the three pipeline sources.

## Test/build signals

Build signals are successful configuration and linking of `MLIRGPUPipelines`. Test signals include `mlir-opt` or equivalent tools being able to register and parse all three GPU lowering pipeline names without missing-pass or missing-symbol failures.

