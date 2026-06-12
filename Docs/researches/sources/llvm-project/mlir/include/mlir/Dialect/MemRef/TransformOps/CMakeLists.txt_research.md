# Research: sources/llvm-project/mlir/include/mlir/Dialect/MemRef/TransformOps/CMakeLists.txt

## Purpose
Configures TableGen generation for MemRef transform dialect extension operations and their documentation.

## Important APIs/data structures
It sets `LLVM_TARGET_DEFINITIONS` to `MemRefTransformOps.td`, generates `MemRefTransformOps.h.inc` and `MemRefTransformOps.cpp.inc`, creates the `MLIRMemRefTransformOpsIncGen` target, and emits transform dialect documentation.

## Control flow
CMake control flow is linear: select the TableGen source, generate declarations, generate definitions, register an include-generation target, then generate docs.

## Dependencies
Depends on MLIR's CMake functions `mlir_tablegen`, `add_mlir_dialect_tablegen_target`, and `add_mlir_doc`, plus the local `MemRefTransformOps.td` file.

## Integration points
The generated includes are consumed by `MemRefTransformOps.h` and implementation files. The include-generation target is used by build dependencies so C++ compilation sees generated op classes.

## Risks
Wrong target definitions or generated filenames would break include paths or produce stale transform op declarations. Documentation generation must use `-dialect=transform` because these ops extend the transform dialect rather than defining a separate MemRef transform dialect.

## Test/build signals
Successful CMake configure and TableGen generation are the main signals. A downstream compile of MemRef transform op implementations verifies the generated include names and target dependency.
