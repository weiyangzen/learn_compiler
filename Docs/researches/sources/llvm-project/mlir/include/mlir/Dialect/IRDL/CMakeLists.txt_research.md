# Research: sources/llvm-project/mlir/include/mlir/Dialect/IRDL/CMakeLists.txt

## Purpose
Adds the IRDL IR subdirectory to the MLIR build from the dialect include tree.

## Important APIs/data structures
The file contains a single CMake command: `add_subdirectory(IR)`.

## Control flow
During CMake configuration, control descends into `mlir/include/mlir/Dialect/IRDL/IR`, where dialect, op, interface, type, attribute, enum, and documentation TableGen rules are declared.

## Dependencies
Depends on the `IR` child directory existing and providing its own `CMakeLists.txt`.

## Integration points
This is the parent hook that makes IRDL include-generation targets visible to the wider MLIR dialect build.

## Risks
Removing or renaming the child directory breaks all generated IRDL headers included by `IRDL.h`. Because the file is minimal, most build behavior is delegated to the child CMake file.

## Test/build signals
CMake configure should enter the `IR` subdirectory. A clean build should be able to generate IRDL dialect, op, interface, type, and attribute include files.
