# Research: sources/llvm-project/mlir/lib/Dialect/Transform/IRDLExtension/CMakeLists.txt

## Purpose
This build file defines the Transform dialect IRDL extension library. It compiles extension registration and operation implementation sources into `MLIRTransformDialectIRDLExtension`.

## Important APIs/data structures
- Uses `add_mlir_dialect_library` to declare an MLIR dialect extension library target.
- Source files are `IRDLExtension.cpp` and `IRDLExtensionOps.cpp`.
- Generated dependency is `MLIRTransformDialectIRDLExtensionOpsIncGen`.
- Public link libraries are `MLIRIR`, `MLIRTransformDialect`, and `MLIRIRDL`.

## Control flow
- CMake creates the library target, ensures generated op includes are available before compilation, and links required MLIR components.
- The target exposes its linked dependencies publicly so downstream extension users see the IR, Transform dialect, and IRDL symbols they need.

## Dependencies
- Depends on generated ODS op declarations for the IRDL transform extension.
- Links against core MLIR IR, the Transform dialect, and IRDL dialect support.

## Integration points
- Provides the build target for code that calls `registerIRDLExtension`.
- Participates in the larger MLIR transform dialect build graph as an optional extension library.

## Risks
- Missing the incgen dependency would make generated `.cpp.inc` includes unavailable at build time.
- Omitting `MLIRIRDL` would break references to IRDL operations and verifier construction.

## Test/build signals
- Primary signal is successful build of `MLIRTransformDialectIRDLExtension`.
- Downstream tests should link this target when parsing or interpreting IRDL transform extension operations.
