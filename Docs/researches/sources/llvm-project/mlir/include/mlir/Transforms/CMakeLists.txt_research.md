# Research: sources/llvm-project/mlir/include/mlir/Transforms/CMakeLists.txt

## Purpose

This CMake file defines tablegen generation targets for MLIR transform pass declarations, C API declarations/implementations, dialect inliner interface declarations, and transform pass documentation.

## Important APIs and Data Structures

- `LLVM_TARGET_DEFINITIONS Passes.td` drives pass and C API generation.
- `mlir_tablegen(Passes.h.inc -gen-pass-decls -name Transforms)` emits pass declarations.
- `mlir_tablegen(Transforms.capi.h.inc -gen-pass-capi-header --prefix Transforms)` emits C API headers.
- `mlir_tablegen(Transforms.capi.cpp.inc -gen-pass-capi-impl --prefix Transforms)` emits C API implementation snippets.
- `add_mlir_dialect_tablegen_target(MLIRTransformsPassIncGen)` defines the pass generation target.
- `DialectInlinerInterface.td` drives dialect-interface declaration generation.
- `add_mlir_doc(Passes GeneralPasses ./ -gen-pass-doc)` emits documentation.

## Control Flow

During configuration/build, CMake sets the active TableGen source, invokes MLIR TableGen generators, registers generated-file targets, then sets a second TableGen source for inliner interface declarations. Documentation generation is also registered from `Passes.td`.

## Dependencies

It depends on MLIR CMake macros, `Passes.td`, `DialectInlinerInterface.td`, and TableGen backends available in the MLIR build.

## Integration Points

Generated `.inc` files are included by transform pass headers/sources and C API wrappers. Downstream libraries depend on `MLIRTransformsPassIncGen` and `MLIRTransformsDialectInterfaceIncGen` to ensure generated headers exist before compilation.

## Risks

Changing target names or output filenames can break include dependencies. The `--prefix Transforms` C API prefix must match C API consumers. Documentation generation depends on `Passes.td` staying valid.

## Test and Build Signals

Signals include successful CMake generation, TableGen target builds, generated pass declarations being included by transform sources, C API build success, and generated `GeneralPasses` documentation updates.
