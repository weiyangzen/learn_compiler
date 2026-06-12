# Research: sources/llvm-project/mlir/include/mlir/Dialect/SparseTensor/IR/CMakeLists.txt

## Purpose
Configures SparseTensor IR TableGen outputs for attributes, enums, types, and operation interfaces.

## Important APIs/data structures
- Generates attr definitions and enum includes from `SparseTensorAttrDefs.td`.
- Generates type definitions from `SparseTensorTypes.td`.
- Generates operation interface declarations/definitions from `SparseTensorInterfaces.td`.
- Adds include-generation targets `MLIRSparseTensorAttrDefsIncGen`, `MLIRSparseTensorTypesIncGen`, and `MLIRSparseTensorInterfacesIncGen`.

## Control flow
CMake switches `LLVM_TARGET_DEFINITIONS` for each TableGen source and emits the corresponding `.inc` files for inclusion by public headers and implementations.

## Dependencies
Depends on MLIR TableGen CMake macros and SparseTensor IR TableGen files.

## Integration points
Generated files are included by `SparseTensor.h` and `SparseTensorInterfaces.h`.

## Risks
Generated file names must match header includes. `SparseTensorTypes.td` is referenced here even though it is outside this work item; this file is the bridge to that generated type surface.

## Test/build signals
Successful generation of attr, enum, type, and interface `.inc` files and compilation of `SparseTensor.h` validate the configuration.
