# Research: sources/llvm-project/mlir/cmake/modules/AddMLIR.cmake

## Purpose
Defines MLIR's core CMake helper API for tablegen, dialect/interface generation, MLIR library targets, aggregate libraries, public C API libraries, tools, installation, and link-check utilities.

## Important APIs/Data Structures
`mlir_tablegen`, `_pdll_tablegen`, `add_mlir_pdll_library`, `add_mlir_dialect`, `add_sharded_ops`, `add_mlir_interface`, `add_mlir_doc`, `add_mlir_example_library`, `add_mlir_library`, `add_mlir_aggregate`, `add_mlir_public_c_api_library`, dialect/conversion/extension/translation wrappers, and `mlir_target_link_libraries`.

## Control Flow
The module wraps lower-level LLVM CMake functions, records generated tablegen outputs, creates meta-target dependencies for headers/docs, builds normal and object libraries, exports aggregate metadata, installs targets, and checks for problematic LLVM link combinations.

## Dependencies
Depends on LLVM CMake modules `TableGen`, `GNUInstallDirs`, and `LLVMDistributionSupport`, plus global LLVM/MLIR variables and CMake generator-expression behavior.

## Integration Points
Included by MLIR top-level builds and out-of-tree dialect examples. Its global properties populate MLIR package exports and drive downstream aggregate/C API/shared-library construction.

## Risks
The module is order-sensitive and heavily relies on target properties and generator expressions. Aggregate libraries require object-library support and installed metadata. There is a likely typo in `set_source_files_properties(${tds}} ...)` that deserves attention if that IDE-only path is used.

## Test/Build Signals
Signals are successful generation of `.inc` files, `mlir-headers`, library targets, install targets, package exports, aggregate shared libraries, and absence of link warnings from `mlir_check_all_link_libraries`.
