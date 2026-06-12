# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/IRDLExtension/CMakeLists.txt

## Purpose
Builds generated headers, definitions, and documentation for Transform dialect IRDL extension ops.

## Important APIs/data structures
Sets `LLVM_TARGET_DEFINITIONS` to `IRDLExtensionOps.td`, generates `IRDLExtensionOps.h.inc` and `.cpp.inc`, creates `MLIRTransformDialectIRDLExtensionOpsIncGen`, and emits dialect op documentation.

## Control flow
CMake runs TableGen declaration generation before definition generation, registers the generated target, then invokes documentation generation.

## Dependencies
Depends on MLIR TableGen CMake macros and `IRDLExtensionOps.td`.

## Integration points
The generated includes are consumed by `IRDLExtensionOps.h` and the corresponding implementation library.

## Risks
Target naming must match downstream CMake dependencies. Missing documentation generation would not break C++ compilation but would reduce dialect reference coverage.

## Test/build signals
Successful build of `MLIRTransformDialectIRDLExtensionOpsIncGen` and generated docs under `Dialects/` confirm this file is wired correctly.
