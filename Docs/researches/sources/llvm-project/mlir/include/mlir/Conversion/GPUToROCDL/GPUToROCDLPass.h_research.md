# Research: sources/llvm-project/mlir/include/mlir/Conversion/GPUToROCDL/GPUToROCDLPass.h

## Purpose
Convert GPU kernel to ROCDL dialect. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `GPUToROCDL` conversion component.

## Important APIs/Data Structures
- Includes: `mlir/Conversion/GPUToROCDL/Runtimes.h`, `mlir/Conversion/LLVMCommon/LoweringOptions.h`, `memory`, `mlir/Conversion/Passes.h.inc`.
- Classes/structs: `Pass`, `LLVMTypeConverter`, `ConversionTarget`, `RewritePatternSet`, `OperationPass`, `GPUModuleOp`, `Chipset`.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `configureGpuToROCDLConversionLegality`, `MLIR_CONVERSION_GPUTOROCDL_GPUTOROCDLPASS_H_`, `GEN_PASS_DECL_CONVERTGPUOPSTOROCDLOPS`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `configureGpuToROCDLConversionLegality`, `Pass`, `LLVMTypeConverter`, `ConversionTarget`, `RewritePatternSet`, `OperationPass`, `GPUModuleOp` to that pipeline.

## Dependencies
It depends on headers `mlir/Conversion/GPUToROCDL/Runtimes.h`, `mlir/Conversion/LLVMCommon/LoweringOptions.h`, `memory`, `mlir/Conversion/Passes.h.inc`; namespace use centers on `mlir`, `amdgpu`, `gpu`.

## Integration Points
Integrated by MLIR conversion pass registration, `GPUToROCDL` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- generated pass declarations must stay synchronized with TableGen pass records
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_GPUTOROCDL_GPUTOROCDLPASS_H_` protects repeated inclusion
- successful build requires generated `Passes.h.inc` declarations to exist
- dialect conversion tests should verify pass registration and pattern legality
