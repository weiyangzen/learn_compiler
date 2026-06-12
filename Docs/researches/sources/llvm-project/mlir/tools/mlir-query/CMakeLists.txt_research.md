# Research: sources/llvm-project/mlir/tools/mlir-query/CMakeLists.txt

## Purpose
This CMake file builds the `mlir-query` executable, a query/matcher driver for MLIR.

## Important APIs/data structures
- Optional `test_libs` adds `MLIRTestDialect` under `MLIR_INCLUDE_TESTS`.
- `add_mlir_tool` declares the executable.
- `mlir_target_link_libraries` links `MLIRQueryLib` and `MLIRRegisterAllDialects`.

## Control flow
CMake conditionally prepares test libs, creates `mlir-query`, updates compile flags, links production and optional test libraries, and checks link libraries.

## Dependencies
It depends on `MLIRQueryLib`, all dialect registration support, and optionally the test dialect library.

## Integration points
The file connects the matcher driver executable to the query library and makes test dialects available for test-mode queries.

## Risks
Missing test dialect linkage breaks tests that query test dialect IR. Missing all-dialect registration limits the query tool's parser coverage.

## Test/build signals
Successful build produces `mlir-query`; test-enabled builds resolve `registerTestDialect`.
