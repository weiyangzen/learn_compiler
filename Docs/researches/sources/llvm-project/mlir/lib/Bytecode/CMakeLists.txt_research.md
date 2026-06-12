# Research: sources/llvm-project/mlir/lib/Bytecode/CMakeLists.txt

## Purpose
This CMake file defines the top-level MLIR bytecode library directory, adds reader and writer subdirectories, and builds the bytecode operation interface library.

## Important APIs/data structures
The file calls `add_subdirectory(Reader)` and `add_subdirectory(Writer)`, then defines `MLIRBytecodeOpInterface` with `add_mlir_library`. The library consists of `BytecodeOpInterface.cpp`, exposes `${MLIR_MAIN_INCLUDE_DIR}/mlir/Bytecode` as an additional header directory, and links publicly to `MLIRIR` and `MLIRSupport`.

## Control Flow
CMake processes the reader and writer directories first, then registers the interface library target. Target dependency resolution later determines actual build order based on generated sources and link libraries.

## Dependencies
This file depends on MLIR's CMake helper `add_mlir_library`, the bytecode source files in this directory, the `Reader` and `Writer` subdirectories, and public link dependencies `MLIRIR` and `MLIRSupport`.

## Integration Points
The target built here is used by bytecode reader and writer code that need the operation interface. The subdirectories provide `MLIRBytecodeReader` and writer-side targets, making this file the root of the bytecode component build.

## Risks
Missing generated interface sources or incorrect public link dependencies can surface as downstream compile/link failures. Since reader and writer are added unconditionally, partial bytecode builds still traverse both subdirectories.

## Test/build signals
Build signals include successful configuration of the Bytecode directory and construction of `MLIRBytecodeOpInterface`, `MLIRBytecodeReader`, and the writer target. CMake-level tests should verify target dependencies expose headers and link libraries to downstream MLIR components.
