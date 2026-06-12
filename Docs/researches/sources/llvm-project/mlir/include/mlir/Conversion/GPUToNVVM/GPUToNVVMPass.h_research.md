# Research: sources/llvm-project/mlir/include/mlir/Conversion/GPUToNVVM/GPUToNVVMPass.h

## Purpose
Convert GPU kernel to NVVM dialect. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `GPUToNVVM` conversion component.

## Important APIs/Data Structures
- Includes: `mlir/Conversion/LLVMCommon/LoweringOptions.h`, `mlir/Dialect/LLVMIR/LLVMTypes.h`, `mlir/IR/PatternMatch.h`, `memory`, `mlir/Conversion/Passes.h.inc`.
- Classes/structs: `LLVMTypeConverter`, `ConversionTarget`, `RewritePatternSet`, `Pass`, `GPUModuleOp`, `MMAMatrixType`.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `convertMMAToLLVMType`, `configureGpuToNVVMConversionLegality`, `configureGpuToNVVMTypeConverter`, `MLIR_CONVERSION_GPUTONVVM_GPUTONVVMPASS_H_`, `GEN_PASS_DECL_CONVERTGPUOPSTONVVMOPS`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `convertMMAToLLVMType`, `configureGpuToNVVMConversionLegality`, `configureGpuToNVVMTypeConverter`, `LLVMTypeConverter`, `ConversionTarget`, `RewritePatternSet`, `Pass`, `GPUModuleOp`, `MMAMatrixType` to that pipeline.

## Dependencies
It depends on headers `mlir/Conversion/LLVMCommon/LoweringOptions.h`, `mlir/Dialect/LLVMIR/LLVMTypes.h`, `mlir/IR/PatternMatch.h`, `memory`, `mlir/Conversion/Passes.h.inc`; namespace use centers on `mlir`, `gpu`.

## Integration Points
Integrated by MLIR conversion pass registration, `GPUToNVVM` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- generated pass declarations must stay synchronized with TableGen pass records
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_GPUTONVVM_GPUTONVVMPASS_H_` protects repeated inclusion
- successful build requires generated `Passes.h.inc` declarations to exist
- dialect conversion tests should verify pass registration and pattern legality
