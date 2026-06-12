# Research: sources/llvm-project/mlir/lib/Dialect/ArmNeon/TransformOps/CMakeLists.txt

## Purpose
This CMake file defines the ArmNeon transform-ops library for transform dialect integration.

## Important APIs/data structures
It creates `MLIRArmNeonVectorTransformOps` from `ArmNeonVectorTransformOps.cpp`, depends on `MLIRArmNeonVectorTransformOpsIncGen`, and links IR, LLVM common conversion, LLVM dialect, Vector dialect, Transform dialect, ArmNeon dialect, and ArmNeon transforms.

## Control Flow
CMake ensures generated transform op declarations are ready, compiles the implementation, and exposes all required dialect and transform dependencies publicly.

## Dependencies
The library depends on generated transform op code and on both ArmNeon transform patterns and dialect definitions.

## Integration Points
Clients that register transform dialect extensions for ArmNeon link this target.

## Risks
The link list is broader than the implementation's immediate includes because transform ops expose pattern population from lower-level libraries. Removing a dependency can break downstream registration or pattern construction.

## Test/build signals
Successful build of `MLIRArmNeonVectorTransformOps` and transform dialect tests that parse and apply ArmNeon transform ops are the main signals.
