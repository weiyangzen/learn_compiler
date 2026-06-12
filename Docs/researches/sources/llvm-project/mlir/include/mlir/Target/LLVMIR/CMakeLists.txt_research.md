# Research: sources/llvm-project/mlir/include/mlir/Target/LLVMIR/CMakeLists.txt

## Purpose
Configures generated include artifacts for LLVMIR target translation interfaces and descends into transform pass generation.

## Important APIs/Data Structures
Defines `LLVM_TARGET_DEFINITIONS` for `LLVMTranslationDialectInterface.td` and `LLVMImportDialectInterface.td`, runs `mlir_tablegen` to emit `.h.inc` declarations, and creates generic TableGen targets. It also calls `add_subdirectory(Transforms)`.

## Control Flow
During CMake generation, TableGen reads each dialect-interface `.td` file and produces included C++ interface declarations before dependent libraries compile.

## Dependencies
Depends on MLIR CMake TableGen macros and the two `.td` files in this directory.

## Integration Points
Integrated by `LLVMImportInterface.h` and `LLVMTranslationInterface.h`, which include the generated `.h.inc` files. Transform pass headers are generated via the nested CMake file.

## Risks
If generated targets are missing from dependencies, headers including `.h.inc` can fail in parallel builds. Interface schema changes must keep the CMake target names stable for downstream dependencies.

## Test/Build Signals
Build signals are successful `MLIRLLVMTranslationDialectInterfaceIncGen` and `MLIRLLVMImportDialectInterfaceIncGen` generation plus compilation of interface headers.
