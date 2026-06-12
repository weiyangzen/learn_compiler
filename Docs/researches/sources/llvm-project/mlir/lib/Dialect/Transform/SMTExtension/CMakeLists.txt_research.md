# Research: sources/llvm-project/mlir/lib/Dialect/Transform/SMTExtension/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTransformSMTExtension` library for SMT-related Transform dialect operations.

## Important APIs/data structures
- `add_mlir_dialect_library(MLIRTransformSMTExtension ...)` declares the extension target.
- Source files are `SMTExtension.cpp` and `SMTExtensionOps.cpp`.
- Generated dependency is `MLIRTransformDialectSMTExtensionOpsIncGen`.
- Public link dependencies are `MLIRIR`, `MLIRTransformDialect`, and `MLIRSMT`.

## Control flow
CMake records the extension sources, generated op dependency, and required public MLIR libraries for downstream users.

## Dependencies
The target depends on core MLIR IR, the Transform dialect, and the SMT dialect/library.

## Integration points
Tools that need SMT transform operations link this library and register the SMT extension with a dialect registry.

## Risks
- The source list references `SMTExtensionOps.cpp`, so the build depends on an implementation file outside this work item's listed files.
- Linkage must include `MLIRSMT` for any generated or implemented SMT extension ops that reference SMT dialect symbols.

## Test/build signals
The main build signal is successful compilation of `MLIRTransformSMTExtension` with generated SMT extension ops. Runtime tests should verify extension registration and parsing/application of SMT transform ops.
