# Research: sources/llvm-project/mlir/lib/Target/IRDLToCpp/CMakeLists.txt

## Purpose
This CMake file defines the `MLIRTargetIRDLToCpp` translation library, which generates C++ from IRDL descriptions using implementation sources and text templates.

## Important APIs/data structures
It uses `add_mlir_translation_library(MLIRTargetIRDLToCpp ...)` with sources `TranslationRegistration.cpp`, `IRDLToCpp.cpp`, and template text files under `Templates/` for dialect, operation, type, and header declarations/definitions.

## Control Flow
CMake creates the translation library target and treats the listed template files as part of the target source set. The target links publicly against `MLIRIR`, `MLIRIRDL`, and `MLIRTranslateLib`.

## Dependencies
The library depends on core MLIR IR, the IRDL dialect/library, and MLIR translation infrastructure. It also depends on the template files remaining at the listed relative paths.

## Integration Points
This target is included by `mlir/lib/Target/CMakeLists.txt`, making IRDL-to-C++ translation available when linked into MLIR translation tools. The template files are integration points between CMake, the C++ generator, and generated output structure.

## Risks
Template file path changes must be mirrored here or configuration/build inputs become stale. Link dependencies must include every dialect/library used by the implementation sources. Because templates are plain text inputs, missing build-system dependency tracking would risk stale generated behavior.

## Test/build signals
Successful build of `MLIRTargetIRDLToCpp` is the first signal. Runtime translation tests for IRDL-to-C++ generation validate that implementation sources can locate and use the listed templates correctly.
