# Research: sources/llvm-project/mlir/lib/Dialect/PDLInterp/IR/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRPDLInterpDialect` library, which contains the IR implementation for the PDL interpreter dialect.

## Important APIs and data structures

- `add_mlir_dialect_library(MLIRPDLInterpDialect ...)` creates the dialect library.
- The source list contains `PDLInterp.cpp`.
- `ADDITIONAL_HEADER_DIRS` points at the PDLInterp include directory.
- `DEPENDS MLIRPDLInterpOpsIncGen` ensures generated interpreter op declarations are available.
- Public link libraries include `MLIRFunctionInterfaces`, `MLIRIR`, `MLIRPDLDialect`, `MLIRInferTypeOpInterface`, and `MLIRSideEffectInterfaces`.

## Control flow

CMake builds `PDLInterp.cpp` after generating the PDLInterp operation headers. The target links against PDL because interpreter operations refer to PDL concepts and types, and against function/type/side-effect interfaces needed by generated or handwritten operation behavior.

## Dependencies

The target depends on generated PDLInterp ops, core MLIR IR support, the PDL dialect library, function interfaces, infer-type interfaces, and side-effect interfaces.

## Integration points

This library is used by pattern lowering and interpretation infrastructure that converts high-level PDL patterns into executable interpreter IR. Its explicit dependency on `MLIRPDLDialect` connects interpreter operations to PDL types and semantics.

## Risks

- Missing `MLIRPDLInterpOpsIncGen` can break parallel builds.
- Omitting `MLIRPDLDialect` would break consumers of PDL types referenced by interpreter ops.
- Adding more interpreter implementation files requires updating the source list.

## Test/build signals

Direct signal is successful build of `MLIRPDLInterpDialect`. Indirect signals are tests that parse PDLInterp IR, lower PDL to PDLInterp, or execute/interrogate interpreter operations.
