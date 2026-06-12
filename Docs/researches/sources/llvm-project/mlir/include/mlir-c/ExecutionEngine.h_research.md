# Research: sources/llvm-project/mlir/include/mlir-c/ExecutionEngine.h

## Purpose
This header provides a minimalist experimental C API for MLIR JIT execution through `MlirExecutionEngine`.

## Important APIs/Data Structures
- `MlirExecutionEngine` is an opaque engine handle.
- `mlirExecutionEngineCreate` builds a JIT from a ModuleOp with optimization level, shared libraries, object dumping, and PIC controls.
- `mlirExecutionEngineInitialize` runs global constructors and prepares runtime state.
- Invocation and lookup APIs include `mlirExecutionEngineInvokePacked`, `mlirExecutionEngineLookupPacked`, and `mlirExecutionEngineLookup`.
- Symbol registration and object dumping are exposed through `mlirExecutionEngineRegisterSymbol` and `mlirExecutionEngineDumpToObjectFile`.

## Control Flow
Clients create the engine from a translatable module, register symbols or provide shared libraries, initialize the engine, invoke or lookup functions, optionally dump an object file, then destroy the engine.

## Dependencies
It depends on `mlir-c/IR.h` for module and string handles and `mlir-c/Support.h` for exported declarations and logical results.

## Integration Points
The engine bridges MLIR modules translated to LLVM IR with native execution. It depends on dialects implementing `LLVMTranslationDialectInterface` and functions tagged for the packed C interface when using `InvokePacked`.

## Risks
The API is described as minimalist and experimental. Modules must be translatable to LLVM IR, symbols must be resolvable before initialization, and packed invocation requires `llvm.emit_c_interface`.

## Test/Build Signals
Signals include JIT creation from a valid LLVM-translatable module, symbol registration tests, packed function invocation tests, and object dump output checks.
