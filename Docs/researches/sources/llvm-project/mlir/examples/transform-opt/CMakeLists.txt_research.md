# Research: sources/llvm-project/mlir/examples/transform-opt/CMakeLists.txt

## Purpose
Builds the `mlir-transform-opt` example tool for the MLIR transform dialect. It defines the required libraries, creates the tool target, links it, updates compile flags, and checks link-library consistency.

## Important APIs/Data Structures
Defines a `LIBS` CMake variable containing MLIR analysis, IR, parser, dialect/pass registration, support, transform dialect, transform dialect transforms, and transforms libraries. Uses `add_mlir_tool`, `target_link_libraries`, `llvm_update_compile_flags`, and `mlir_check_all_link_libraries`.

## Control Flow
CMake first populates `LIBS`, then declares the `mlir-transform-opt` executable from `mlir-transform-opt.cpp`, adds library dependencies, links the same libraries privately, applies LLVM compile flags, and validates link libraries.

## Dependencies
Depends on the source file `mlir-transform-opt.cpp` and MLIR libraries for parsing, registering dialects/extensions/passes, and transform dialect functionality.

## Integration Points
Part of the MLIR examples build, independent of the Toy tutorial files. It produces a standalone tool for experimenting with transform dialect pipelines.

## Risks
The `DEPENDS ${LIBS}` usage assumes the listed library targets are valid dependency targets. Missing transform dialect libraries or registration libraries will appear as build or link failures.

## Test/Build Signals
Successful build and link of `mlir-transform-opt` is the primary signal. Runtime smoke tests should parse MLIR and load transform dialect passes/dialects without missing registration errors.
