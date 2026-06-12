# Research: sources/llvm-project/mlir/include/mlir/Dialect/Affine/TransformOps/CMakeLists.txt

## Purpose
Configures TableGen generation and docs for Affine Transform dialect operations.

## Important APIs/data structures
Generates `AffineTransformOps.h.inc` and `AffineTransformOps.cpp.inc`, registers target `MLIRAffineTransformOpsIncGen`, and emits docs under `AffineLoopTransformOps`.

## Control flow
CMake sets `LLVM_TARGET_DEFINITIONS` to `AffineTransformOps.td`, runs op declaration/definition generation, adds the TableGen target, then generates transform dialect docs.

## Dependencies
Relies on MLIR op TableGen and documentation generation macros.

## Integration points
Generated files are included by `AffineTransformOps.h` and implementation libraries for the transform dialect extension.

## Risks
The doc generation uses `-dialect=transform` because these ops live in Transform dialect namespace, not Affine dialect proper; using the wrong dialect would produce incorrect docs.

## Test/build signals
Successful generated include and docs build. Adding a transform op should update both generated headers and transform docs.
