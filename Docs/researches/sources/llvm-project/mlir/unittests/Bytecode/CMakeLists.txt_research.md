# Research: sources/llvm-project/mlir/unittests/Bytecode/CMakeLists.txt

## Purpose
This CMake file defines the MLIR bytecode unit test target. It registers `BytecodeTest.cpp` as `MLIRBytecodeTests` and links the libraries needed to read, write, and parse MLIR bytecode.

## Important APIs/Data Structures
The important CMake APIs are `add_mlir_unittest` and `mlir_target_link_libraries`. The target links `MLIRBytecodeReader`, `MLIRBytecodeWriter`, and `MLIRParser` privately.

## Control Flow
CMake evaluates the file when the top-level MLIR unittests directory adds the `Bytecode` subdirectory. It creates the executable/test target and attaches private link dependencies.

## Dependencies
The file depends on the `add_mlir_unittest` function defined by the parent unittests CMake file and on MLIR CMake helper macros. It assumes the bytecode reader, bytecode writer, and parser libraries have been defined earlier in the LLVM/MLIR build.

## Integration Points
This is the build integration point for bytecode gtests. Without this file, `BytecodeTest.cpp` would not be compiled into the MLIR unit test suite.

## Risks
Missing link libraries surface as unresolved symbols in bytecode tests. Adding new tests that use more dialects or IR support may require extending the private link list.

## Test/Build Signals
A successful configure and build of `MLIRBytecodeTests` confirms the target wiring. Runtime signal comes from executing the gtest target and seeing all `Bytecode.*` tests pass.
