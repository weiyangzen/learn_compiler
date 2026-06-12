# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/LoopExtension/CMakeLists.txt

## Purpose
Configures TableGen generation and documentation for Transform loop extension operations.

## Important APIs/data structures
Generates `LoopExtensionOps.h.inc` and `.cpp.inc`, registers `MLIRTransformDialectLoopExtensionOpsIncGen`, and emits op docs for the Transform dialect.

## Control flow
CMake sets `LLVM_TARGET_DEFINITIONS`, runs two TableGen invocations, creates the generated target, then runs doc generation.

## Dependencies
Depends on `LoopExtensionOps.td` and MLIR TableGen CMake helpers.

## Integration points
Generated files feed `LoopExtensionOps.h` and the loop extension implementation.

## Risks
Downstream libraries must depend on the generated target or generated headers may be missing during parallel builds.

## Test/build signals
Successful build of `MLIRTransformDialectLoopExtensionOpsIncGen` and generated dialect docs are the build signals.
