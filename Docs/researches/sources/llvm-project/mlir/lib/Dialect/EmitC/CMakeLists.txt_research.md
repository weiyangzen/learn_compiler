# Research: sources/llvm-project/mlir/lib/Dialect/EmitC/CMakeLists.txt

## Purpose
This top-level CMake file for the EmitC dialect adds its IR and Transforms subdirectories.

## Important APIs/data structures
It uses two `add_subdirectory` calls: `IR` and `Transforms`.

## Control flow
CMake delegates all concrete target declarations to the nested CMake files, keeping the top-level dialect build entry minimal.

## Dependencies
Dependencies are specified by the nested IR and Transforms targets rather than here.

## Integration points
The file integrates EmitC into the larger MLIR dialect build tree by ensuring both dialect definitions and transform passes are included.

## Risks
Any new top-level EmitC component directory must be added here or it will not be built. The file itself has no behavior beyond delegation.

## Test/build signals
A full MLIR configure/build should descend into both EmitC subdirectories. Missing target errors in EmitC IR or transform tests would indicate nested build integration problems.
