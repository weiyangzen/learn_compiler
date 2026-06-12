# Research: sources/llvm-project/mlir/include/mlir/Dialect/WasmSSA/CMakeLists.txt

## Purpose
This CMake file makes the WasmSSA include tree participate in the MLIR build by adding its `IR` subdirectory.

## Important APIs/Data Structures
The only build API used is `add_subdirectory(IR)`. There are no C++ or TableGen data structures in this file.

## Control Flow
CMake processes this directory and immediately descends into `IR`, where the dialect's TableGen targets and documentation rules are declared.

## Dependencies
It depends on the existence of `sources/llvm-project/mlir/include/mlir/Dialect/WasmSSA/IR/CMakeLists.txt`.

## Integration Points
This is the parent build hook connecting the WasmSSA dialect include definitions to MLIR's dialect build tree.

## Risks
If this line is removed or the subdirectory name changes, WasmSSA generated headers and dialect documentation would not be built from this include tree.

## Test/Build Signals
The build signal is CMake successfully configuring the `IR` subdirectory and discovering its TableGen targets.
