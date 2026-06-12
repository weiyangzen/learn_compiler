# Research: sources/llvm-project/mlir/lib/Dialect/Shape/Transforms/CMakeLists.txt

## Purpose
This CMake file defines the Shape dialect transforms library `MLIRShapeOpsTransforms`. It collects the Shape transform implementations and declares their generated headers and link dependencies.

## Important APIs/data structures
The central build API is `add_mlir_dialect_library`. The library sources are `BufferizableOpInterfaceImpl.cpp`, `OutlineShapeComputation.cpp`, `RemoveShapeConstraints.cpp`, and `ShapeToShapeLowering.cpp`. The target depends on `MLIRShapeTransformsIncGen`, which provides generated pass declarations from TableGen.

## Control Flow
CMake evaluates the source list, records additional include roots under `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/ShapeOps/Transforms`, wires the generated pass dependency, then links the target against the public MLIR components needed by the transform sources.

## Dependencies
The target links Arith, Bufferization dialect, Bufferization transforms, core IR, MemRef dialect, Pass, Shape dialect, Support, and generic Transforms. These dependencies reflect the transform implementations: bufferization interfaces, tensor/shape region rewrites, shape-to-shape lowering, and greedy rewrite infrastructure.

## Integration Points
Downstream MLIR tools and libraries use `MLIRShapeOpsTransforms` to register and run Shape-specific passes and external interfaces. This file is also the build integration point for any new Shape transform source added under this directory.

## Risks
The `ADDITIONAL_HEADER_DIRS` path uses `ShapeOps/Transforms`, while the current source include path is `mlir/Dialect/Shape/Transforms`; any include-directory mismatch can hide missing header dependencies depending on global include paths. Adding a transform without updating `DEPENDS` or `target_link_libraries` can produce generated-header or link failures only in some build configurations.

## Test/build signals
The primary signal is successful CMake generation and compilation of `MLIRShapeOpsTransforms`. Pass-level tests should verify that the linked library is present in tools that register Shape passes, especially for bufferization external model registration and generated pass constructors from `MLIRShapeTransformsIncGen`.
