# Research: sources/llvm-project/mlir/unittests/Dialect/Transform/CMakeLists.txt

## Purpose
This CMake file defines the transform dialect unit-test target `MLIRTransformDialectTests` and includes the transform extension tests in this subset.

## Important APIs/Data Structures
The build APIs are `add_mlir_unittest` and `mlir_target_link_libraries`. The target includes `BuildOnlyExtensionTest.cpp` and `Preload.cpp`.

## Control Flow
CMake declares the unit-test executable and then links transform-related MLIR libraries privately.

## Dependencies
Explicit dependencies are `MLIRFuncDialect`, `MLIRTestTransformDialect`, `MLIRTransformDebugExtension`, `MLIRTransformDialect`, and `MLIRTransformDialectTransforms`.

## Integration Points
This file connects the transform dialect unit tests to the MLIR build and makes the debug/test transform dialect extensions available for the preload test.

## Risks
Missing or stale link dependencies would surface as unresolved symbols for transform interpreter utilities, debug extension operations, or func dialect registration.

## Test/Build Signals
Successful build of `MLIRTransformDialectTests` indicates the transform dialect, debug extension, test transform dialect, and transform dialect transform support are link-compatible.
