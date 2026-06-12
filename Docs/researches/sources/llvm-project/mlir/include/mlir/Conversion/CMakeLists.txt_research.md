# Research: sources/llvm-project/mlir/include/mlir/Conversion/CMakeLists.txt

## Purpose
set(LLVM_TARGET_DEFINITIONS Passes.td). It wires this include subtree into the generated MLIR build graph rather than declaring runtime behavior.

## Important APIs/Data Structures
- CMake commands: `set`, `mlir_tablegen`, `add_mlir_generic_tablegen_target`, `add_mlir_doc`, `add_subdirectory`.
- MLIR build helpers: `add_mlir_generic_tablegen_target`, `add_mlir_doc`.
- Subdirectories or configured includes: `ConvertToLLVM`, `ConvertToEmitC`.

## Control Flow
The file is evaluated by CMake during configuration. Control passes from top-level inclusion into `ConvertToLLVM`, `ConvertToEmitC`; generated header rules and subdirectory traversal are established before any C++ compilation.

## Dependencies
It depends on CMake/LLVM MLIR build helper macros `add_mlir_generic_tablegen_target`, `add_mlir_doc`, `set`, `mlir_tablegen`, `add_subdirectory` and on subdirectories `ConvertToLLVM`, `ConvertToEmitC` being present.

## Integration Points
Integrated by MLIR conversion pass registration, `CMakeLists` library builds, and downstream tools that populate rewrite patterns or create conversion passes.

## Risks
- generated pass declarations must stay synchronized with TableGen pass records
- conversion helper signatures affect many rewrite patterns and legalization paths
- build graph omissions may surface only as missing generated headers later in the compile

## Test/Build Signals
- successful build requires generated `Passes.h.inc` declarations to exist
- CMake configure/generate is the primary validation path
- dialect conversion tests should verify pass registration and pattern legality
