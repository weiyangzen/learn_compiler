# Research: sources/llvm-project/mlir/include/mlir/Dialect/EmitC/Transforms/CMakeLists.txt

## Purpose
Defines generated pass declarations, C API fragments, and docs for EmitC transforms.

## Important APIs/Data Structures
Uses `LLVM_TARGET_DEFINITIONS Passes.td`, `mlir_tablegen` for `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc`, `MLIREmitCTransformsIncGen`, and `add_mlir_doc`.

## Control Flow
CMake runs TableGen over the EmitC pass definitions and registers the generated include target before generating pass docs.

## Dependencies
Depends on local `Passes.td` and MLIR pass TableGen macros.

## Integration Points
Generated pass declarations are included by `EmitC/Transforms/Passes.h`; C API fragments integrate with MLIR's pass C API.

## Risks
Target names and `-name EmitC`/`--prefix EmitC` must remain consistent with C++ and C API include users.

## Test/Build Signals
Build signals are generated pass/C API include files and `EmitCPasses` documentation.
