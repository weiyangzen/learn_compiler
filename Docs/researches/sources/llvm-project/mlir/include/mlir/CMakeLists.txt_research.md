# Research: sources/llvm-project/mlir/include/mlir/CMakeLists.txt

## Purpose
add_subdirectory(Bytecode). It wires this include subtree into the generated MLIR build graph rather than declaring runtime behavior.

## Important APIs/Data Structures
- CMake commands: `add_subdirectory`.
- MLIR build helpers: none declared directly.
- Subdirectories or configured includes: `Bytecode`, `Conversion`, `Dialect`, `IR`, `Interfaces`, `Reducer`, `Target`, `Transforms`.

## Control Flow
The file is evaluated by CMake during configuration. Control passes from top-level inclusion into `Bytecode`, `Conversion`, `Dialect`, `IR`, `Interfaces`, `Reducer`, `Target`, `Transforms`; generated header rules and subdirectory traversal are established before any C++ compilation.

## Dependencies
It depends on CMake/LLVM MLIR build helper macros `add_subdirectory` and on subdirectories `Bytecode`, `Conversion`, `Dialect`, `IR`, `Interfaces`, `Reducer`, `Target`, `Transforms` being present.

## Integration Points
Integrated by the parent CMake configure step; it makes generated headers and subdirectories visible to the rest of the MLIR include build.

## Risks
- build graph omissions may surface only as missing generated headers later in the compile

## Test/Build Signals
- CMake configure/generate is the primary validation path
