# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/CMakeLists.txt

## Purpose
Connects the Func dialect top-level directory to IR, transform, and Transform dialect extension generation.

## Important APIs/Data Structures
Contains `add_subdirectory(IR)`, `add_subdirectory(Transforms)`, and `add_subdirectory(TransformOps)`.

## Control Flow
CMake descends into Func IR generation, pass generation, and transform-op generation as part of the root dialect traversal.

## Dependencies
Depends on the three local subdirectories and MLIR CMake infrastructure in those children.

## Integration Points
This is the parent integration point for core `func` ops, Func passes, and transform dialect operations that manipulate functions.

## Risks
Dropping a child directory would omit generated headers required by downstream includes or pass pipelines.

## Test/Build Signals
CMake configure and generated targets `MLIRFuncOpsIncGen`, `MLIRFuncTransformsIncGen`, and `MLIRFuncTransformOpsIncGen` are the main signals.
