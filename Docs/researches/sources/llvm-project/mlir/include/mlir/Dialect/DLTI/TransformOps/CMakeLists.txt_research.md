# Research: sources/llvm-project/mlir/include/mlir/Dialect/DLTI/TransformOps/CMakeLists.txt

## Purpose
Defines TableGen generation for DLTI-related Transform dialect operations.

## Important APIs/Data Structures
Uses `LLVM_TARGET_DEFINITIONS DLTITransformOps.td`, `mlir_tablegen` for op declarations/definitions, `MLIRDLTITransformOpsIncGen`, and `add_mlir_doc` for transform-dialect op documentation.

## Control Flow
CMake generates `DLTITransformOps.h.inc` and `.cpp.inc` from the local TableGen file and registers a documentation target.

## Dependencies
Depends on MLIR TableGen macros and `DLTITransformOps.td`.

## Integration Points
Generated includes are consumed by `DLTITransformOps.h` and the transform dialect extension implementation.

## Risks
A mismatch between generated target and include names will break users. Transform ops are emitted under the Transform dialect, not the `dlti` dialect, so the doc dialect flag matters.

## Test/Build Signals
Build signals are generated DLTI transform op includes and docs.
