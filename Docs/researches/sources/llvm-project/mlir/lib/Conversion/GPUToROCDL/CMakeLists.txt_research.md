# Research: sources/llvm-project/mlir/lib/Conversion/GPUToROCDL/CMakeLists.txt

## Purpose
This CMake file defines the MLIR GPU-to-ROCDL conversion library and its generated rewrite dependency.

## Important APIs/data structures
It sets `LLVM_TARGET_DEFINITIONS` to `GPUToROCDL.td`, invokes `mlir_tablegen(GPUToROCDL.cpp.inc -gen-rewriters)`, creates the public tablegen target `MLIRGPUToROCDLIncGen`, and defines `MLIRGPUToROCDLTransforms`.

## Control Flow
Build configuration first generates the tablegen rewrite include, then compiles `LowerGpuOpsToROCDLOps.cpp` into the conversion library. The library declares dependencies on generated conversion pass headers and the generated ROCDL rewrite include.

## Dependencies
Linked public libraries include arith, math, AMDGPU, func, GPU runtime, LLVM common, LLVM dialect, memref, ROCDL dialect, and pass support conversion libraries.

## Integration Points
The generated `GPUToROCDL.cpp.inc` is included by `LowerGpuOpsToROCDLOps.cpp`. The library exports GPU-to-ROCDL lowering functionality to MLIR conversion pipelines and pass registration code.

## Risks
The tablegen file is currently mostly a placeholder, so any generated-pattern assumptions must be verified before adding DRR rules. Missing link dependencies would surface as compile or link failures in conversion builds.

## Test/build signals
The primary signal is successful generation of `MLIRGPUToROCDLIncGen` and linking of `MLIRGPUToROCDLTransforms`. Runtime behavior is covered indirectly by tests that run GPU-to-ROCDL conversion passes.
