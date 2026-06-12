# Research: sources/llvm-project/mlir/lib/Target/LLVMIR/Dialect/Builtin/CMakeLists.txt

## Purpose
Builds the builtin-to-LLVMIR translation library.

## Important APIs/data structures
Defines `MLIRBuiltinToLLVMIRTranslation`.

## Control Flow
Compiles `BuiltinToLLVMIRTranslation.cpp` and links it with core MLIR/LLVM dialect/export support.

## Dependencies
`MLIRIR`, `MLIRLLVMDialect`, `MLIRSupport`, `MLIRTargetLLVMIRExport`, and LLVM Core.

## Integration Points
Linked into the to-LLVMIR translation registration target so module-level builtin handling is available.

## Risks
If this library is not linked into registration, even otherwise valid modules may lack the builtin interface needed by export.

## Test/build signals
Successful library build and basic `mlir-to-llvmir` module translation tests.
