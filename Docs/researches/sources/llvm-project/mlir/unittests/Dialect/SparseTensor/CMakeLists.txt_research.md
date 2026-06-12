# Research: sources/llvm-project/mlir/unittests/Dialect/SparseTensor/CMakeLists.txt

## Purpose
This CMake file defines the sparse tensor dialect unit-test target for the listed subset. It wires `MergerTest.cpp` into an MLIR unittest executable named `MLIRSparseTensorTests`.

## Important APIs/Data Structures
The important build macros are `add_mlir_unittest` and `mlir_target_link_libraries`. No C++ data structures are defined here.

## Control Flow
CMake first declares the test target and its source file, then attaches private link dependencies. The build graph is linear and limited to compiling `MergerTest.cpp` into the sparse tensor test target.

## Dependencies
The only explicit library dependency is `MLIRSparseTensorUtils`, which provides the merger utilities exercised by the test.

## Integration Points
This file is the integration point between the sparse tensor unit test source and the MLIR unittest build system. It determines the executable target that test runners invoke.

## Risks
If additional sparse tensor test sources are added without updating this target, they will not run. If `MLIRSparseTensorUtils` stops exporting required merger symbols, this target will fail at compile or link time.

## Test/Build Signals
Successful configuration and linking of `MLIRSparseTensorTests` show that the sparse tensor utility library is available to the merger tests.
