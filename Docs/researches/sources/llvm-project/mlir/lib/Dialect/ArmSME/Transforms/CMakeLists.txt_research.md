# Research: sources/llvm-project/mlir/lib/Dialect/ArmSME/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRArmSMETransforms` library.

## Important APIs/data structures
It compiles `EnableArmStreaming.cpp`, `OuterProductFusion.cpp`, `TileAllocation.cpp`, and `VectorLegalization.cpp`. It depends on `MLIRArmSMETransformsIncGen` and links Pass, ArmSME dialect, Func, Vector, Index, SCF, SCF transforms, and Func transforms.

## Control Flow
CMake builds all ArmSME transform pass implementations into one public library and exposes the ArmSME transform header directory.

## Dependencies
The dependencies reflect pass definitions, ArmSME IR construction, function-level passes, vector rewrites, index ops, and SCF utilities.

## Integration Points
Compiler pipelines link this target to create ArmSME streaming, outer-product fusion, tile allocation, and vector legalization passes.

## Risks
This file includes transform sources beyond the current research subset, so changes in those files can require dependency updates here. Missing generated pass dependencies would break pass declaration includes.

## Test/build signals
Successful build of `MLIRArmSMETransforms` and pass tests for streaming enablement, outer-product fusion, tile allocation, and vector legalization validate this target.
