# Research: sources/llvm-project/mlir/include/mlir/Conversion/MemRefToSPIRV/MemRefToSPIRV.h

## Purpose
MemRef to SPIR-V Patterns. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `MemRefToSPIRV` conversion component.

## Important APIs/Data Structures
- Includes: `mlir/Dialect/SPIRV/IR/SPIRVEnums.h`, `mlir/Transforms/DialectConversion.h`, `memory`.
- Classes/structs: `SPIRVTypeConverter`, `MemorySpaceToStorageClassConverter`.
- Enums and typedef-style aliases: `MemorySpaceToStorageClassMap`.
- Functions and generated declarations: `mapMemorySpaceToVulkanStorageClass`, `mapVulkanStorageClassToMemorySpace`, `mapMemorySpaceToOpenCLStorageClass`, `mapOpenCLStorageClassToMemorySpace`, `getMemorySpaceToStorageClassTarget`, `MLIR_CONVERSION_MEMREFTOSPIRV_MEMREFTOSPIRV_H`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `mapMemorySpaceToVulkanStorageClass`, `mapVulkanStorageClassToMemorySpace`, `mapMemorySpaceToOpenCLStorageClass`, `mapOpenCLStorageClassToMemorySpace`, `getMemorySpaceToStorageClassTarget`, `SPIRVTypeConverter`, `MemorySpaceToStorageClassConverter` to that pipeline.

## Dependencies
It depends on headers `mlir/Dialect/SPIRV/IR/SPIRVEnums.h`, `mlir/Transforms/DialectConversion.h`, `memory`; namespace use centers on `mlir`, `spirv`.

## Integration Points
Integrated by MLIR conversion pass registration, `MemRefToSPIRV` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_MEMREFTOSPIRV_MEMREFTOSPIRV_H` protects repeated inclusion
- dialect conversion tests should verify pass registration and pattern legality
