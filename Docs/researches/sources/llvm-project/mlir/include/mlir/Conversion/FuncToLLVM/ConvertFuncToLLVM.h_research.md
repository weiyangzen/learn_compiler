# Research: sources/llvm-project/mlir/include/mlir/Conversion/FuncToLLVM/ConvertFuncToLLVM.h

## Purpose
Convert Func to LLVM. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `FuncToLLVM` conversion component.

## Important APIs/Data Structures
- Includes: `mlir/Interfaces/FunctionInterfaces.h`.
- Classes/structs: `LLVMFuncOp`, `ConversionPatternRewriter`, `DialectRegistry`, `LLVMTypeConverter`, `RewritePatternSet`, `SymbolTable`, `SymbolTableCollection`.
- Enums and typedef-style aliases: none declared directly.
- Functions and generated declarations: `registerConvertFuncToLLVMInterface`, `MLIR_CONVERSION_FUNCTOLLVM_CONVERTFUNCTOLLVM_H`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `registerConvertFuncToLLVMInterface`, `LLVMFuncOp`, `ConversionPatternRewriter`, `DialectRegistry`, `LLVMTypeConverter`, `RewritePatternSet`, `SymbolTable`, `SymbolTableCollection` to that pipeline.

## Dependencies
It depends on headers `mlir/Interfaces/FunctionInterfaces.h`; namespace use centers on `mlir`, `LLVM`.

## Integration Points
Integrated by MLIR conversion pass registration, `FuncToLLVM` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_FUNCTOLLVM_CONVERTFUNCTOLLVM_H` protects repeated inclusion
- APIs expose success/failure results for negative-path tests
- dialect conversion tests should verify pass registration and pattern legality
