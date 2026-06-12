# Research: sources/llvm-project/mlir/include/mlir/Dialect/MLProgram/Transforms/CMakeLists.txt

## Purpose
This CMake file generates MLProgram transform pass declarations, C API pass declarations/definitions, a TableGen target, and pass documentation.

## Important APIs/data structures
It sets `LLVM_TARGET_DEFINITIONS` to `Passes.td`, runs `mlir_tablegen` for `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc`, creates `MLIRMLProgramPassIncGen`, and emits `MLProgramPasses` docs.

## Control flow
CMake configures the pass TableGen target first, then emits C API artifacts with prefix `MLProgram`, registers the dialect tablegen target, and finally configures documentation generation from the same TableGen source.

## Dependencies
It depends on `Passes.td` and MLIR CMake TableGen macros. Generated files are included by `Passes.h` and C API implementation sources outside this header subset.

## Integration points
The generated pass declarations integrate MLProgram transform passes with C++ pass creation/registration and the MLIR C API. Documentation integrates with generated pass docs.

## Risks
Wrong prefix or pass name settings would break generated C API symbols. If `Passes.td` changes without regenerating or wiring the target, `Passes.h` includes may become stale.

## Test/build signals
CMake configuration and TableGen generation validate this file. Compilation of C++ and C API pass registration users verifies generated include compatibility.
