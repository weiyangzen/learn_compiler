# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/Transforms/CMakeLists.txt

## Purpose
Configures TableGen generation for GPU transform pass declarations, C API pass wrappers, and generated pass documentation.

## Important APIs/data structures
The file targets `Passes.td`, generates `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc`, creates `MLIRGPUPassIncGen`, and emits GPU pass docs.

## Control flow
CMake sets the target definitions, runs `mlir_tablegen` for C++ pass declarations and C API files, registers a dialect TableGen target, then invokes `add_mlir_doc`.

## Dependencies
Depends on MLIR CMake TableGen macros and the `Passes.td` file in the same directory.

## Integration points
`Transforms/Passes.h` includes `Passes.h.inc` for generated declarations and registration. MLIR C API builds consume the generated C API files.

## Risks
Generated filename changes must be reflected in includes and source build rules. The `-name GPU` and `--prefix GPU` values affect generated symbol naming and C API stability.

## Test/build signals
A clean build should generate all pass include files before compiling GPU transform code. Documentation builds should include `GPUPasses`.
