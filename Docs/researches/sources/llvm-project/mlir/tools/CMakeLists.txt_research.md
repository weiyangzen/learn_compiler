# Research: sources/llvm-project/mlir/tools/CMakeLists.txt

## Purpose
This CMake file is the top-level build dispatcher for MLIR command-line tools. It adds subdirectories for common tools and conditionally enables `mlir-runner` only when the execution engine is available.

## Important APIs/data structures
- `add_subdirectory(...)` wires tool subprojects into the build.
- `if(MLIR_ENABLE_EXECUTION_ENGINE)` gates the runner tool on JIT/execution-engine support.

## Control flow
CMake processes the listed subdirectories in order: LSP server, optimizer, parser fuzzer, PDLL LSP server, query, reducer, rewrite, shared library, translate, tblgen LSP server, and tblgen-to-irdl. It then conditionally adds `mlir-runner`.

## Dependencies
The file depends on CMake variables set by the broader MLIR/LLVM build, especially `MLIR_ENABLE_EXECUTION_ENGINE`. Individual subdirectories declare their own libraries and LLVM components.

## Integration points
This file is the integration point between MLIR's tools directory and the rest of the LLVM CMake build. Adding or removing a tool from this list controls whether that tool's CMake file participates in configuration.

## Risks
Omitting a tool subdirectory silently removes it from normal builds. Adding execution-engine-dependent tools without guards can break builds that disable JIT support.

## Test/build signals
The build signal is CMake configuration successfully descending into the intended tool directories. `mlir-runner` should only appear in generated build targets when `MLIR_ENABLE_EXECUTION_ENGINE` is true.
