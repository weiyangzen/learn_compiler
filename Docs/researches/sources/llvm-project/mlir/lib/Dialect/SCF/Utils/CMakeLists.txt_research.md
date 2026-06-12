# Research: sources/llvm-project/mlir/lib/Dialect/SCF/Utils/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRSCFUtils` dialect utility library. It collects SCF loop transformation helpers and affine canonicalization helpers into a linkable MLIR component.

## Important APIs/data structures

- `add_mlir_dialect_library(MLIRSCFUtils ...)` creates the library target.
- Source membership includes `AffineCanonicalizationUtils.cpp` and `Utils.cpp`.
- `ADDITIONAL_HEADER_DIRS` points at the public SCF include tree.
- `LINK_LIBS PUBLIC` exposes required MLIR libraries to downstream users.

## Control Flow

CMake configures the target by registering its two implementation files, associating it with SCF headers, and wiring public link dependencies. Consumers that link `MLIRSCFUtils` inherit dependencies such as affine, arith, func, SCF, side-effect interfaces, support, and transforms.

## Dependencies

The target depends on `MLIRAffineDialect`, `MLIRAffineAnalysis`, `MLIRAnalysis`, `MLIRArithDialect`, `MLIRDialectUtils`, `MLIRFuncDialect`, `MLIRIR`, `MLIRSCFDialect`, `MLIRSideEffectInterfaces`, `MLIRSupport`, and `MLIRTransforms`.

## Integration Points

This target is the build-system integration point for SCF utility code used by MLIR transforms and dialect clients. Adding or removing SCF utility source files here directly changes what implementations are available when downstream targets link `MLIRSCFUtils`.

## Risks

Missing a dependency can surface as link failures or fragile transitive dependency assumptions in downstream components. Adding a source file without the needed TableGen or dialect library dependency can break incremental or standalone builds.

## Test/build signals

The primary signal is successful CMake generation and linking of `MLIRSCFUtils` and downstream MLIR transform tests. Changes should be validated by building MLIR SCF utilities and running tests that exercise SCF loop transformations and affine canonicalization.
