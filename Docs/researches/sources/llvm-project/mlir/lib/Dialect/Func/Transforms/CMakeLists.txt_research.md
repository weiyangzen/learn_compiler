# Research: sources/llvm-project/mlir/lib/Dialect/Func/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the Func transform pass library.

## Important APIs/data structures
The target is `MLIRFuncTransforms`, compiled from `DuplicateFunctionElimination.cpp` and `FuncConversions.cpp`, with generated dependency `MLIRFuncTransformsIncGen`.

## Control flow
CMake declares pass/conversion sources, the public transform header directory, generated pass dependency, and public MLIR libraries.

## Dependencies
The target links `MLIRFuncDialect`, `MLIRIR`, `MLIRMemRefDialect`, `MLIRPass`, and `MLIRTransforms`.

## Integration points
Pass pipelines and conversion drivers link this library for duplicate function elimination and Func conversion helper patterns.

## Risks
The link list must include any dialect/interface used by conversion patterns. New pass sources must be added here and to generated pass declarations when needed.

## Test/build signals
Successful build validates pass generation and linkage. Func transform tests for duplicate elimination and type conversion patterns exercise this target.
