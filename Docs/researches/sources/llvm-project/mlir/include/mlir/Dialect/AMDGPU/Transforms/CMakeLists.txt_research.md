# Research: sources/llvm-project/mlir/include/mlir/Dialect/AMDGPU/Transforms/CMakeLists.txt

## Purpose
Defines TableGen generation for AMDGPU transform pass declarations, C API wrappers, and pass documentation.

## Important APIs/data structures
Generates `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc` from `Passes.td` with the AMDGPU pass name/prefix. Registers target `MLIRAMDGPUTransformsIncGen`.

## Control flow
CMake sets `LLVM_TARGET_DEFINITIONS` to `Passes.td`, invokes `mlir_tablegen` three times, creates the dialect tablegen target, then emits pass docs via `add_mlir_doc`.

## Dependencies
Relies on MLIR pass TableGen support and pass C API generation.

## Integration points
`Passes.h` includes `Passes.h.inc` to expose pass declarations and registration. C API generated files are used by MLIR C bindings when available.

## Risks
The `--prefix AMDGPU` value must match external C API naming expectations. Incorrect target naming can leave pass headers unavailable to transform implementation libraries.

## Test/build signals
Successful generation of AMDGPU pass include files and docs is the build signal. Adding a pass in `Passes.td` should cause new declarations in `Passes.h.inc`.
