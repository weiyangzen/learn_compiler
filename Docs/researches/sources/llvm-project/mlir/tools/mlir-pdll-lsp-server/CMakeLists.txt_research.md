# Research: sources/llvm-project/mlir/tools/mlir-pdll-lsp-server/CMakeLists.txt

## Purpose
This CMake file builds the `mlir-pdll-lsp-server` executable for PDLL language-server support.

## Important APIs/data structures
- `LIBS` contains `MLIRPdllLspServerLib`.
- `add_mlir_tool` declares the executable and lists the library as a dependency.
- `target_link_libraries`, `llvm_update_compile_flags`, and `mlir_check_all_link_libraries` complete target setup.

## Control flow
CMake defines the library list, creates the tool from `mlir-pdll-lsp-server.cpp`, links it privately to the PDLL LSP library, updates compile flags, and validates link libraries.

## Dependencies
It depends on MLIR CMake helpers and `MLIRPdllLspServerLib`.

## Integration points
The file connects the thin executable entry point to the reusable PDLL LSP server implementation.

## Risks
Because the executable delegates all behavior to the library, missing or incorrect linkage is the main risk.

## Test/build signals
Successful build produces `mlir-pdll-lsp-server` and verifies link completeness.
