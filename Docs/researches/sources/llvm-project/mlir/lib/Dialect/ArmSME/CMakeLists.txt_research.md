# Research: sources/llvm-project/mlir/lib/Dialect/ArmSME/CMakeLists.txt

## Purpose
This top-level CMake file wires the ArmSME dialect subtree into the MLIR build.

## Important APIs/data structures
It uses `add_subdirectory` for `IR` and `Transforms`.

## Control Flow
CMake descends into the ArmSME IR library and transform library directories. Each subdirectory owns its library definition and generated dependencies.

## Dependencies
This file's dependencies are structural: the `IR` and `Transforms` subdirectories must exist and provide valid CMake targets.

## Integration Points
Including this directory enables ArmSME dialect definitions, utilities, and transformation passes in parent MLIR builds.

## Risks
New ArmSME component directories require updates here. Removing or renaming listed directories breaks CMake configuration.

## Test/build signals
Successful CMake configuration through the ArmSME subtree and successful builds of `MLIRArmSMEDialect` and `MLIRArmSMETransforms` validate this file.
