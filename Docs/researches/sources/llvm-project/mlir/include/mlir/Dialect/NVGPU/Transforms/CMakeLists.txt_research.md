# Research: sources/llvm-project/mlir/include/mlir/Dialect/NVGPU/Transforms/CMakeLists.txt

## Purpose
Configures TableGen generation for NVGPU pass declarations, C API declarations/definitions, and pass documentation.

## Important APIs/data structures
Targets `Passes.td`, generates `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc` using the `NVGPU` name/prefix, creates `MLIRNVGPUPassIncGen`, and emits `NVGPUPasses` docs.

## Control flow
The CMake flow selects the pass definition file, invokes TableGen for C++ and C API outputs, creates the generation target, then generates documentation.

## Dependencies
Depends on MLIR pass TableGen CMake helpers and the local `Passes.td`.

## Integration points
Generated files are included by `Transforms/Passes.h` and C API build units for pass registration.

## Risks
Incorrect prefixing would break generated C API names. Missing the generation target would cause pass headers to be unavailable to implementation files.

## Test/build signals
Successful generation and compilation of NVGPU pass declarations and C API files are primary signals.
