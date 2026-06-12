# Research: sources/llvm-project/mlir/include/mlir/Dialect/GPU/TransformOps/CMakeLists.txt

## Purpose
Configures TableGen generation for GPU transform dialect operations and generated documentation.

## Important APIs/data structures
The file sets `LLVM_TARGET_DEFINITIONS` to `GPUTransformOps.td`, generates `GPUTransformOps.h.inc` and `GPUTransformOps.cpp.inc`, creates the `MLIRGPUTransformOpsIncGen` target, and adds transform op documentation.

## Control flow
CMake invokes `mlir_tablegen` twice for op declarations and definitions, then registers a dialect TableGen target and documentation generation rule.

## Dependencies
Depends on MLIR CMake macros such as `mlir_tablegen`, `add_mlir_dialect_tablegen_target`, and `add_mlir_doc`.

## Integration points
`GPUTransformOps.h` includes the generated header, and implementation files include the generated definitions. Build targets depending on GPU transform ops must depend on `MLIRGPUTransformOpsIncGen`.

## Risks
If the target definition path or generated filenames drift from includes, builds fail. Missing doc generation flags would not affect compilation but would reduce generated dialect docs.

## Test/build signals
CMake configure and Ninja generation should create the include generation target. A clean build should produce both `.inc` files before compiling GPU transform op sources.
