# Research: sources/llvm-project/mlir/include/mlir/Conversion/OpenMPToLLVM/ConvertOpenMPToLLVM.h

## Purpose
Utils to convert from the OpenMP dialect. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `OpenMPToLLVM` conversion component.

## Important APIs/Data Structures
- Includes: `memory`, `mlir/Conversion/Passes.h.inc`.
- Classes/structs: `DialectRegistry`, `LLVMTypeConverter`, `ConversionTarget`, `MLIRContext`, `Pass`, `RewritePatternSet`.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `registerConvertOpenMPToLLVMInterface`, `MLIR_CONVERSION_OPENMPTOLLVM_CONVERTOPENMPTOLLVM_H`, `GEN_PASS_DECL_CONVERTOPENMPTOLLVMPASS`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `registerConvertOpenMPToLLVMInterface`, `DialectRegistry`, `LLVMTypeConverter`, `ConversionTarget`, `MLIRContext`, `Pass`, `RewritePatternSet` to that pipeline.

## Dependencies
It depends on headers `memory`, `mlir/Conversion/Passes.h.inc`; namespace use centers on `mlir`.

## Integration Points
Integrated by MLIR conversion pass registration, `OpenMPToLLVM` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- generated pass declarations must stay synchronized with TableGen pass records
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_OPENMPTOLLVM_CONVERTOPENMPTOLLVM_H` protects repeated inclusion
- successful build requires generated `Passes.h.inc` declarations to exist
- dialect conversion tests should verify pass registration and pattern legality
