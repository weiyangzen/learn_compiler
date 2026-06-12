# Research: sources/llvm-project/mlir/include/mlir/Dialect/SPIRV/Transforms/CMakeLists.txt

## Purpose
Configures TableGen generation for SPIR-V transform pass declarations, C API declarations/definitions, registration hooks, and pass documentation.

## Important APIs/data structures
- `set(LLVM_TARGET_DEFINITIONS Passes.td)` selects the pass definition source.
- `mlir_tablegen(Passes.h.inc -gen-pass-decls -name SPIRV)` emits C++ pass declarations consumed by `Passes.h`.
- C API generation uses `--prefix SPIRV`.
- `add_mlir_dialect_tablegen_target(MLIRSPIRVPassIncGen)` creates the generated include target.
- `add_mlir_doc(Passes SPIRVPasses ./ -gen-pass-doc)` emits pass docs.

## Control flow
CMake configures TableGen outputs from `Passes.td`; compile targets later include the generated `.inc` files.

## Dependencies
Depends on MLIR CMake macros and `Passes.td` in the same directory.

## Integration points
Provides generated pass declarations/registration for SPIR-V transformation libraries and C API bindings.

## Risks
Renaming the pass TD file or pass namespace without updating this file breaks generated include paths or registration symbols. C API prefix changes can break downstream users.

## Test/build signals
Successful TableGen generation of `Passes.h.inc`, `Passes.capi.h.inc`, and `Passes.capi.cpp.inc` is the main signal. Documentation generation validates pass TD parsing.
