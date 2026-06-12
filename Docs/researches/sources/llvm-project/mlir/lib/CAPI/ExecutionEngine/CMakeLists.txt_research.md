# Research: sources/llvm-project/mlir/lib/CAPI/ExecutionEngine/CMakeLists.txt

## Purpose
This CMake file builds the optional `MLIRCAPIExecutionEngine` library for the MLIR C API JIT wrapper.

## Important APIs/data structures
It sets `LLVM_LINK_COMPONENTS` to `nativecodegen`, `native`, `orcjit`, and `support`, then declares `MLIRCAPIExecutionEngine` with `ExecutionEngine.cpp` and public links to `MLIRBuiltinToLLVMIRTranslation`, `MLIRExecutionEngine`, and `MLIRLLVMToLLVMIRTranslation`.

## Control Flow
This file is reached only when the parent CAPI CMake includes the directory under `MLIR_ENABLE_EXECUTION_ENGINE`. It then creates one library target; runtime control flow lives in `ExecutionEngine.cpp`.

## Dependencies
Depends on LLVM native/ORC JIT components and MLIR LLVM translation/execution engine libraries. The C++ source also registers OpenMP translation even though this CMake target lists the core translation libraries here.

## Integration Points
The target exposes JIT creation/invocation APIs to C clients and is included in the aggregate C API library only when the parent option enables this directory.

## Risks
Build risks include disabled or unavailable LLVM native target/JIT components, missing translation library linkage, and option mismatch where clients expect ExecutionEngine symbols when the option is off.

## Test/build signals
A healthy build compiles and links `MLIRCAPIExecutionEngine` with ORC/native LLVM support. Runtime tests should JIT and invoke a simple lowered module.

