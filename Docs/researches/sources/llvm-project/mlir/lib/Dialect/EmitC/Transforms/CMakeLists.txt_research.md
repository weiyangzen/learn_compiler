# Research: sources/llvm-project/mlir/lib/Dialect/EmitC/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the EmitC transform library.

## Important APIs/data structures
The target is `MLIREmitCTransforms`, compiled from `Transforms.cpp`, `FormExpressions.cpp`, `TypeConversions.cpp`, and `WrapFuncInClass.cpp`. It depends on generated pass declarations through `MLIREmitCTransformsIncGen`.

## Control flow
CMake gathers the transform sources, declares the public transform header directory, generated dependency, and public libraries needed by the pass and pattern implementations.

## Dependencies
The target links `MLIRIR`, `MLIRPass`, `MLIREmitCDialect`, and `MLIRTransforms`.

## Integration points
Downstream tools link this target to access EmitC pass registration, expression formation/folding patterns, type conversion helpers, and function-to-class wrapping patterns.

## Risks
Transform source additions must be reflected here. Missing pass generation dependencies can break builds that include generated pass headers.

## Test/build signals
Successful build of `MLIREmitCTransforms` validates pass TableGen integration. EmitC transform pass tests should exercise each listed source file.
