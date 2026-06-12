# Research: sources/llvm-project/mlir/lib/Dialect/X86/Utils/CMakeLists.txt

## Purpose

This CMake file defines the `MLIRX86Utils` dialect utility library. The library packages `X86Utils.cpp` so X86 transform implementations can share VNNI layout checks, read/write tracing, accumulator shuffling, and pair-validation helpers.

## Important APIs/data structures

- The library target is declared with `add_mlir_dialect_library(MLIRX86Utils ...)`.
- The only source in this target is `X86Utils.cpp`.
- `ADDITIONAL_HEADER_DIRS` points to `${MLIR_MAIN_INCLUDE_DIR}/mlir/Dialect/X86/Utils`.
- Public link dependencies include `MLIRAffineDialect`, `MLIRDialectUtils`, `MLIRFuncDialect`, `MLIRIR`, `MLIRLinalgDialect`, and `MLIRVectorDialect`.

## Control Flow

CMake configures this target as an MLIR dialect library, registers the source file, exposes the X86 utility include directory, and publishes the link libraries required by users of the target. There is no runtime control flow in this file.

## Dependencies

The target depends on MLIR affine, dialect utility, func, IR, linalg, and vector components. Those dependencies match the utility implementation, which inspects affine maps, linalg contraction dimensions, SCF/vector operations, and MLIR type utilities.

## Integration Points

X86 transform libraries include `mlir/Dialect/X86/Utils/X86Utils.h` and link against `MLIRX86Utils` to reuse common contraction-layout helpers. This CMake target is the build-system bridge between the utility implementation and transform files such as the BF16 FMA, packed dot-product, and AMX dot-product lowerings.

## Risks

Missing or stale link dependencies would surface as compile or link failures in X86 transform targets. Adding new helpers to `X86Utils.cpp` that depend on additional dialects requires updating this file, otherwise downstream builds can fail depending on link order and platform. Incorrect header directory configuration can break out-of-tree or generated include builds.

## Test/build signals

The primary signal is a successful MLIR build with `MLIRX86Utils` and all dependent X86 transform libraries linked. Build-system tests or CMake generation should confirm the target is visible, `X86Utils.cpp` is compiled once, and downstream transform libraries resolve the utility symbols.
