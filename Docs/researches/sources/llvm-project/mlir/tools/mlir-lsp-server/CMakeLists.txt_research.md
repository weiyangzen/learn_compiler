# Research: sources/llvm-project/mlir/tools/mlir-lsp-server/CMakeLists.txt

## Purpose
This CMake file builds the `mlir-lsp-server` executable and links it with the MLIR LSP server library, all dialect/pass/extension registration libraries, and optional test libraries.

## Important APIs/data structures
- `LLVM_OPTIONAL_SOURCES` is set to `null.cpp` for CMake source bookkeeping.
- `LLVM_LINK_COMPONENTS` requests `Core`, `Support`, and `AsmParser`.
- `test_libs` is populated only under `MLIR_INCLUDE_TESTS`.
- `add_mlir_tool`, `mlir_target_link_libraries`, `target_link_libraries`, `llvm_update_compile_flags`, and `mlir_check_all_link_libraries` define and validate the target.

## Control flow
CMake conditionally accumulates test libraries, defines the production `LIBS`, creates the tool from `mlir-lsp-server.cpp`, links production and optional test libraries, updates compile flags, and checks link completeness.

## Dependencies
Production dependencies include `MLIRLspServerLib`, `MLIRRegisterAllDialects`, `MLIRRegisterAllExtensions`, and `MLIRRegisterAllPasses`. Test builds add MLIR test dialect/pass libraries, including rewrite tests when PDL pattern matching is enabled.

## Integration points
The file connects the small executable main to the reusable LSP server implementation and makes test dialects available for LSP regression tests when requested.

## Risks
Incorrect optional test linkage can break `MLIR_INCLUDE_TESTS` builds or leave LSP tests without test dialect registrations. Missing registration libraries reduce language-server awareness of built-in MLIR constructs.

## Test/build signals
Successful build produces `mlir-lsp-server` with all checked link libraries. In test-enabled builds, references from the main file to test registration functions should resolve.
