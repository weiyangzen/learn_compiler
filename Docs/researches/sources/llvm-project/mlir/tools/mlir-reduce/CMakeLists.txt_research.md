# Research: sources/llvm-project/mlir/tools/mlir-reduce/CMakeLists.txt

## Purpose
This CMake file builds `mlir-reduce`, the MLIR test-case reducer.

## Important APIs/data structures
- Optional `test_libs` contains `MLIRTestDialect`.
- `LIBS` includes `MLIRReduceLib`, all dialect registration, and all pass registration.
- `add_mlir_tool`, `mlir_target_link_libraries`, `target_link_libraries`, and link-check helpers configure the target.

## Control flow
CMake conditionally adds test libraries, defines production libraries, creates the `mlir-reduce` target, links production and optional test libraries, updates compile flags, and validates links.

## Dependencies
It depends on `MLIRReduceLib`, `MLIRRegisterAllDialects`, `MLIRRegisterAllPasses`, and optionally the test dialect.

## Integration points
This file wires the reducer executable to reusable reducer infrastructure and the dialect/pass registry needed to parse and transform test cases.

## Risks
Without all-pass/all-dialect registration, reductions over many MLIR inputs would fail to parse or transform. Test mode depends on optional test dialect linkage.

## Test/build signals
Successful build produces `mlir-reduce`; test-enabled builds resolve test dialect registration.
