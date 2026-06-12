# Research: sources/llvm-project/mlir/lib/Dialect/Affine/IR/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRAffineDialect` library target and lists the source files, generated dependencies, include roots, and public link libraries required to build the affine dialect IR implementation.

## Important APIs/data structures
- `add_mlir_dialect_library(MLIRAffineDialect ...)` declares the dialect library.
- Source files included in the target are `AffineMemoryOpInterfaces.cpp`, `AffineOps.cpp`, `AffineValueMap.cpp`, `InferIntDivisibilityOpInterfaceImpl.cpp`, `InferIntRangeInterfaceImpls.cpp`, and `ValueBoundsOpInterfaceImpl.cpp`.
- `ADDITIONAL_HEADER_DIRS` points at `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/Affine`.
- `DEPENDS` lists generated include targets: `MLIRAffineMemoryOpInterfacesIncGen` and `MLIRAffineOpsIncGen`.
- `LINK_LIBS PUBLIC` exposes dependencies such as MLIR IR, memref, arith, UB, shaped/side-effect/type/range/divisibility/value-bounds interfaces, loop-like interfaces, and dialect utilities.

## Control Flow
CMake evaluates this file when configuring the MLIR affine dialect directory. It creates one library target from the listed implementation files, ensures generated TableGen headers are available before compilation, and attaches public link dependencies so downstream targets that link `MLIRAffineDialect` receive the interface and dialect libraries needed by affine op declarations and implementations.

## Dependencies
- MLIR CMake infrastructure providing `add_mlir_dialect_library`.
- Generated affine op and memory-interface TableGen targets.
- Public MLIR libraries: `MLIRArithDialect`, `MLIRDialectUtils`, `MLIRIR`, `MLIRInferIntDivisibilityOpInterface`, `MLIRInferIntRangeInterface`, `MLIRInferTypeOpInterface`, `MLIRLoopLikeInterface`, `MLIRMemRefDialect`, `MLIRShapedOpInterfaces`, `MLIRSideEffectInterfaces`, `MLIRUBDialect`, and `MLIRValueBoundsOpInterface`.

## Integration Points
- This target is the build boundary that packages affine op implementations for MLIR tools and downstream dialect/pass libraries.
- Adding a new affine IR implementation file requires listing it here.
- Adding a new external interface implementation usually requires both a source-file entry and a public link dependency for the interface library.
- TableGen changes in affine op definitions flow through the `DEPENDS` generated targets used by this library.

## Risks
- Missing a source file from the target can produce link-time missing-symbol errors for op methods or interface registration functions.
- Missing a public link dependency may compile locally but fail for downstream targets that depend on affine dialect headers or promised interfaces.
- Removing generated dependencies can introduce parallel-build races where generated `.inc` files are included before they exist.
- Over-broad public dependencies increase transitive linkage, but under-declaring them is riskier for MLIR component builds.

## Test/build signals
- Configuration should create the `MLIRAffineDialect` target without missing TableGen dependencies.
- A clean parallel build should not race on `AffineOps.cpp.inc` or affine memory interface generated includes.
- Link tests for `mlir-opt` or affine dialect users should resolve affine op methods, value-bounds registration, integer range/divisibility methods, and memory op interface implementations.
- Component or shared-library builds are useful for catching incorrect `LINK_LIBS PUBLIC` declarations.
