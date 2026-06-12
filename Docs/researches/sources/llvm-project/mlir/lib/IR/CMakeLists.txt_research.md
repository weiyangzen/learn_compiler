# Research: sources/llvm-project/mlir/lib/IR/CMakeLists.txt

## Purpose

`CMakeLists.txt` defines the `MLIRIR` library target, which compiles the core MLIR IR implementation. It enumerates IR source files, optional PDL pattern-matching support, generated TableGen dependencies, public link dependencies, and additional include directories for the IR library.

## Important APIs/data structures

- `MLIR_ENABLE_PDL_IN_PATTERNMATCH` controls whether `PDL/PDLPatternMatch.cpp` is included through the `pdl_src` variable.
- `add_mlir_library(MLIRIR ...)` declares the core IR library target.
- Source entries include affine expression/map support, attributes, types, builtin dialect support, diagnostics, dialect management, dominance, operations, regions, symbol table, verifier, values, and visitors.
- `ADDITIONAL_HEADER_DIRS` points to `${MLIR_MAIN_INCLUDE_DIR}/mlir/IR`.
- `DEPENDS` lists generated include targets such as builtin attributes/types/dialect/ops, interfaces, side effects, symbols, tensor encoding, and operation assembly interfaces.
- `LINK_LIBS PUBLIC MLIRSupport` exposes support-library linkage to users of `MLIRIR`.

## Control Flow

CMake first conditionally initializes `pdl_src` when PDL-in-pattern-match support is enabled. It then calls `add_mlir_library` with the fixed IR source list plus `${pdl_src}`. During the build, CMake ensures the listed TableGen generation targets run before compiling sources that include generated `.inc` files. Finally, `MLIRIR` links publicly against `MLIRSupport`.

## Dependencies

The build target depends on generated MLIR interface and dialect artifacts, including builtin dialect definitions, builtin operation/type/attribute definitions, call/cast/data-layout/fold/region/side-effect/symbol interfaces, tensor encoding, quant storage, and operation assembly dialect interfaces. At source level, the target groups most files under `mlir/lib/IR`.

## Integration Points

`MLIRIR` is a foundational library consumed by most MLIR tools, dialect libraries, parser/printer code, pass infrastructure, and transformations. The source files in this work item are included directly in this target. The generated dependency list is the build integration point between TableGen definitions and the C++ implementations that include them.

## Risks

Omitting a source file can produce link failures or missing runtime behavior even when headers compile. Omitting a generated dependency can produce nondeterministic parallel-build failures when `.inc` files are used before generation. Adding public link dependencies unnecessarily can expand downstream link surfaces. The optional PDL source must remain conditional to preserve builds that disable `MLIR_ENABLE_PDL_IN_PATTERNMATCH`.

## Test/build signals

The main signal is a successful build of the `MLIRIR` target in clean and parallel builds. Configuration coverage should include both values of `MLIR_ENABLE_PDL_IN_PATTERNMATCH`. Any changes to files that include generated `.inc` headers should be checked against the `DEPENDS` list. Downstream MLIR tool linkage is a strong integration signal because many components depend on `MLIRIR`.
