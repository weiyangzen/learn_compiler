# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/PDLExtension/CMakeLists.txt

## Purpose
Configures generated C++ includes and documentation for the Transform dialect PDL extension.

## Important APIs/data structures
Sets `LLVM_TARGET_DEFINITIONS` to `PDLExtensionOps.td`, emits `PDLExtensionOps.h.inc` and `.cpp.inc`, creates `MLIRTransformDialectPDLExtensionOpsIncGen`, and generates op docs.

## Control flow
CMake runs op declaration generation, op definition generation, target creation, and documentation generation in that order.

## Dependencies
Depends on MLIR TableGen helpers and `PDLExtensionOps.td`.

## Integration points
Generated includes are consumed by `PDLExtensionOps.h` and the PDL extension implementation.

## Risks
Parallel builds need correct dependencies on the generated target. The documentation target must stay aligned with the transform dialect name.

## Test/build signals
Build success for `MLIRTransformDialectPDLExtensionOpsIncGen` and generated dialect docs indicate correct wiring.
