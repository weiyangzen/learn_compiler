# Research: sources/llvm-project/mlir/include/mlir/Conversion/GPUCommon/AttrToSPIRVConverter.h

## Purpose
GPU attributes conversion to SPIR-V. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `GPUCommon` conversion component.

## Important APIs/Data Structures
- Includes: `mlir/Dialect/GPU/IR/GPUDialect.h`, `mlir/Dialect/SPIRV/IR/SPIRVEnums.h`.
- Classes/structs: none declared directly.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `addressSpaceToStorageClass`, `MLIR_CONVERSION_GPUCOMMON_ATTRTOSPIRVCONVERTER_H_`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `addressSpaceToStorageClass` to that pipeline.

## Dependencies
It depends on headers `mlir/Dialect/GPU/IR/GPUDialect.h`, `mlir/Dialect/SPIRV/IR/SPIRVEnums.h`; namespace use centers on `mlir`.

## Integration Points
Integrated by MLIR conversion pass registration, `GPUCommon` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_GPUCOMMON_ATTRTOSPIRVCONVERTER_H_` protects repeated inclusion
- dialect conversion tests should verify pass registration and pattern legality
