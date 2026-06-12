# Research: sources/llvm-project/mlir/include/mlir/Dialect/Func/Transforms/CMakeLists.txt

## Purpose
Defines generated pass declarations, C API fragments, and docs for Func transforms.

## Important APIs/Data Structures
Uses `LLVM_TARGET_DEFINITIONS Passes.td`, `mlir_tablegen` for `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc`, target `MLIRFuncTransformsIncGen`, and pass documentation generation.

## Control Flow
CMake runs TableGen on Func pass definitions and exposes generated headers to pass implementations and users.

## Dependencies
Depends on local `Passes.td` and MLIR pass TableGen macros.

## Integration Points
Generated pass declarations are included by `Func/Transforms/Passes.h` and C API fragments integrate with MLIR pass bindings.

## Risks
The TableGen `-name Func` and C API prefix must remain synchronized with include users and generated symbol names.

## Test/Build Signals
Build signals are generated Func pass include files and docs.
