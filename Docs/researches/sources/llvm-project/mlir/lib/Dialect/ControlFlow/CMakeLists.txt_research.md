# Research: sources/llvm-project/mlir/lib/Dialect/ControlFlow/CMakeLists.txt

## Purpose
This CMake file delegates ControlFlow dialect build setup to its IR and Transforms subdirectories.

## Important APIs/data structures
It uses two `add_subdirectory` commands: `IR` and `Transforms`.

## Control Flow
CMake first visits the IR directory, where the ControlFlow dialect library is defined, then visits Transforms for dialect-specific transformations.

## Dependencies
No direct target dependencies are declared in this file. Dependency declarations are owned by the subdirectories.

## Integration Points
This file connects the top-level dialect dispatcher to both ControlFlow operation definitions and ControlFlow transforms.

## Risks
Leaving out either subdirectory would partially remove ControlFlow functionality from the build. New ControlFlow subcomponents need to be added here explicitly.

## Test/build signals
Successful configuration should include both `ControlFlow/IR` and `ControlFlow/Transforms`. Missing dialect ops or transform targets would indicate a delegation or subdirectory target issue.
