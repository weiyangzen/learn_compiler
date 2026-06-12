# Research: sources/llvm-project/mlir/lib/Dialect/ArmNeon/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRArmNeonTransforms` library containing ArmNeon lowering patterns.

## Important APIs/data structures
It compiles `LowerContractToNeonPatterns.cpp`, depends on `MLIRArmNeonIncGen`, and links ArmNeon, Func, Vector, IR, LLVM common conversion, and LLVM dialect libraries.

## Control Flow
CMake builds contraction-lowering pattern implementations as a reusable library separate from the dialect and transform-op registration layers.

## Dependencies
The dependency set reflects pattern construction over Vector/Func IR and ArmNeon ops, with LLVM conversion libraries available for downstream lowering context.

## Integration Points
The transform-op library and target-specific lowering pipelines link `MLIRArmNeonTransforms` to access `populateLowerContractionToNeonI8MMPatterns` and `populateLowerContractionToNeonBFMMLAPatterns`.

## Risks
New lowering files or generated pass dependencies must be added here. Missing Vector or ArmNeon links would surface as unresolved symbols.

## Test/build signals
Successful build of `MLIRArmNeonTransforms` and vector-to-Neon lowering tests are the relevant signals.
