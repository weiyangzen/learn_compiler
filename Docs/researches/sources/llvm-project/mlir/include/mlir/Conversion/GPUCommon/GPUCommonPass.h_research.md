# Research: sources/llvm-project/mlir/include/mlir/Conversion/GPUCommon/GPUCommonPass.h

## Purpose
MLIR GPU runtime support. It declares public conversion pass, pattern population, type conversion, or helper APIs for the `GPUCommon` conversion component.

## Important APIs/Data Structures
- Includes: `mlir/Dialect/GPU/Utils/GPUUtils.h`, `mlir/Dialect/LLVMIR/LLVMDialect.h`, `mlir/IR/Builders.h`, `mlir/IR/Types.h`, `mlir/Support/LLVM.h`, `llvm/ADT/StringRef.h`, `functional`, `mlir/Conversion/Passes.h.inc`.
- Classes/structs: `LLVMContext`, `Module`, `LLVMTypeConverter`, `Location`, `ModuleOp`, `Operation`, `RewritePatternSet`, `TypeConverter`, `Pass`, `GPUModuleOp`, `LLVMDialect`, `FunctionCallBuilder`.
- Enums and typedef-style aliases: `AddressSpace`, `LoweringCallback`, `MemorySpaceMapping`.
- Functions and generated declarations: `functionType`, `MLIR_CONVERSION_GPUCOMMON_GPUCOMMONPASS_H_`, `GEN_PASS_DECL_GPUTOLLVMCONVERSIONPASS`.

## Control Flow
Conversion flow starts when a pass or driver constructs a conversion target/type converter, calls the declared population helpers, and lets dialect conversion apply the generated rewrite patterns. This header contributes declarations such as `functionType`, `LLVMContext`, `Module`, `LLVMTypeConverter`, `Location`, `ModuleOp`, `Operation`, `RewritePatternSet`, `TypeConverter`, `Pass`, plus 2 more to that pipeline.

## Dependencies
It depends on headers `mlir/Dialect/GPU/Utils/GPUUtils.h`, `mlir/Dialect/LLVMIR/LLVMDialect.h`, `mlir/IR/Builders.h`, `mlir/IR/Types.h`, `mlir/Support/LLVM.h`, `llvm/ADT/StringRef.h`, `functional`, `mlir/Conversion/Passes.h.inc`; namespace use centers on `llvm`, `mlir`, `gpu`, `LLVM`.

## Integration Points
Integrated by MLIR conversion pass registration, `GPUCommon` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- generated pass declarations must stay synchronized with TableGen pass records
- conversion helper signatures affect many rewrite patterns and legalization paths

## Test/Build Signals
- header guard `MLIR_CONVERSION_GPUCOMMON_GPUCOMMONPASS_H_` protects repeated inclusion
- successful build requires generated `Passes.h.inc` declarations to exist
- dialect conversion tests should verify pass registration and pattern legality
