# Research: sources/llvm-project/mlir/include/mlir/Conversion/AsyncToLLVM/AsyncToLLVM.h

## Purpose
Convert Async to LLVM dialect. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `AsyncToLLVM` conversion component.

## Important APIs/Data Structures
- Includes: `memory`, `mlir/Conversion/Passes.h.inc`.
- Classes/structs: `ConversionTarget`, `Pass`, `MLIRContext`, `TypeConverter`, `RewritePatternSet`.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `MLIR_CONVERSION_ASYNCTOLLVM_ASYNCTOLLVM_H`, `GEN_PASS_DECL_CONVERTASYNCTOLLVMPASS`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `ConversionTarget`, `Pass`, `MLIRContext`, `TypeConverter`, `RewritePatternSet` to that pipeline.

## Dependencies
It depends on headers `memory`, `mlir/Conversion/Passes.h.inc`; namespace use centers on `mlir`.

## Integration Points
Integrated by MLIR conversion pass registration, `AsyncToLLVM` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- generated pass declarations must stay synchronized with TableGen pass records
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_ASYNCTOLLVM_ASYNCTOLLVM_H` protects repeated inclusion
- successful build requires generated `Passes.h.inc` declarations to exist
- dialect conversion tests should verify pass registration and pattern legality
