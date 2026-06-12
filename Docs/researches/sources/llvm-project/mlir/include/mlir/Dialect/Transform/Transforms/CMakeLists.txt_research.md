# Research: sources/llvm-project/mlir/include/mlir/Dialect/Transform/Transforms/CMakeLists.txt

## Purpose
Generates Transform dialect pass declarations, C API pass wrappers, and pass documentation.

## Important APIs/data structures
Uses `Passes.td` to generate `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc` with pass group name/prefix `Transform`. Creates `MLIRTransformDialectTransformsIncGen`.

## Control flow
CMake performs pass declaration generation, C API header generation, C API implementation generation, target registration, and documentation generation.

## Dependencies
Depends on `Passes.td` and MLIR pass TableGen support.

## Integration points
Generated declarations are included by `Passes.h`, while C API outputs are used by MLIR C bindings for pass registration.

## Risks
The pass name/prefix must stay synchronized with C++ and C API consumers. Missing generated target dependencies can break parallel builds.

## Test/build signals
Build of `MLIRTransformDialectTransformsIncGen`, generated C API files, and pass-doc generation validate this configuration.
