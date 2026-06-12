# Research: sources/llvm-project/mlir/lib/Conversion/GPUToSPIRV/GPUToSPIRVPass.cpp

## Purpose
This file implements the module pass that converts GPU kernel modules to SPIR-V modules while preserving original GPU modules when needed by launch operations.

## Important APIs/data structures
The central class is `GPUToSPIRVPass`, generated from `ConvertGPUToSPIRVBase`. It exposes `createConvertGPUToSPIRVPass(bool mapMemorySpace)`. Helper methods read `spirv::TargetEnvAttr` from `gpu.module` targets or default lookup.

## Control Flow
The pass walks top-level modules, clones each `gpu.module`, and inserts the clone either inside the original GPU module for OpenCL Kernel capability or after it for shader-style targets. For each clone, it optionally maps memref memory spaces to SPIR-V storage classes, constructs a `SPIRVConversionTarget` and `SPIRVTypeConverter`, registers MMA and named-barrier type conversions, populates GPU WMMA, SCF, arith, memref, func, and vector patterns, then applies full conversion. For OpenCL kernel capability, original `gpu.func` ops are replaced with empty `func.func` declarations marked as kernels.

## Dependencies
It depends on GPU-to-SPIRV patterns, SPIR-V conversion infrastructure, and companion arith/func/memref/SCF/vector-to-SPIRV conversions.

## Integration Points
This pass orchestrates the lower-level pattern files by invoking `populateGPUToSPIRVPatterns`, `populateGpuWMMAToSPIRVCoopMatrixKHRConversionPatterns`, `populateMMAToSPIRVCoopMatrixTypeConversion`, and `populateGPUNamedBarrierToSPIRVTypeConversion`.

## Risks
Cloning and insertion order differ by target capability, so symbol visibility and runner expectations matter. Memory-space mapping can fail before dialect conversion. Each cloned module may have a different target environment.

## Test/build signals
Tests should check cloned module placement, memory-space legalization failures, full conversion failure propagation, OpenCL replacement of original GPU functions, and cooperative matrix pattern availability.
