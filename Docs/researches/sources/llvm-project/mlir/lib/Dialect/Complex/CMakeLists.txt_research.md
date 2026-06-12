# Research: sources/llvm-project/mlir/lib/Dialect/Complex/CMakeLists.txt

## Purpose
This CMake file delegates the Complex dialect build to its IR subdirectory.

## Important APIs/data structures
The only command is `add_subdirectory(IR)`.

## Control Flow
When CMake reaches `mlir/lib/Dialect/Complex`, it immediately descends into `Complex/IR`, where the actual `MLIRComplexDialect` library is defined.

## Dependencies
There are no direct library dependencies in this file; they are declared in `Complex/IR/CMakeLists.txt`.

## Integration Points
This file connects the top-level dialect dispatcher to the Complex dialect IR implementation. It is intentionally minimal because Complex has no Transforms or auxiliary subdirectories in this source subset.

## Risks
Any additional Complex subcomponents would need explicit subdirectory entries here. As written, only the IR library participates in the build.

## Test/build signals
Build configuration should visit `Complex/IR`; missing Complex dialect symbols would point to this delegation or the IR CMake file.
