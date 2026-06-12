# Research: sources/llvm-project/mlir/include/mlir/Conversion/MemRefToSPIRV/MemRefToSPIRVPass.h

## Purpose
MemRef to SPIR-V Passes. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `MemRefToSPIRV` conversion component.

## Important APIs/Data Structures
- Includes: `mlir/Dialect/SPIRV/IR/SPIRVEnums.h`, `mlir/Pass/Pass.h`, `mlir/Conversion/Passes.h.inc`.
- Classes/structs: `ModuleOp`.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `createMapMemRefStorageClassPass`, `MLIR_CONVERSION_MEMREFTOSPIRV_MEMREFTOSPIRVPASS_H`, `GEN_PASS_DECL_MAPMEMREFSTORAGECLASS`, `GEN_PASS_DECL_CONVERTMEMREFTOSPIRVPASS`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `createMapMemRefStorageClassPass`, `ModuleOp` to that pipeline.

## Dependencies
It depends on headers `mlir/Dialect/SPIRV/IR/SPIRVEnums.h`, `mlir/Pass/Pass.h`, `mlir/Conversion/Passes.h.inc`; namespace use centers on `mlir`.

## Integration Points
Integrated by MLIR conversion pass registration, `MemRefToSPIRV` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- generated pass declarations must stay synchronized with TableGen pass records
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_MEMREFTOSPIRV_MEMREFTOSPIRVPASS_H` protects repeated inclusion
- successful build requires generated `Passes.h.inc` declarations to exist
- dialect conversion tests should verify pass registration and pattern legality
