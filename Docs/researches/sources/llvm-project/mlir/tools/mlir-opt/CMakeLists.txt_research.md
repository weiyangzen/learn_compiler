# Research: sources/llvm-project/mlir/tools/mlir-opt/CMakeLists.txt

## Purpose
This CMake file builds both the `mlir-opt` executable and an `MLIRMlirOptMain` library form of its main implementation. It wires production registration libraries, optional test pass/dialect libraries, and plugin symbol export.

## Important APIs/data structures
- `test_libs` conditionally aggregates many MLIR test pass libraries under `MLIR_INCLUDE_TESTS`.
- `LIBS` includes `MLIROptLib`, all dialect/pass/extension registration libraries, and LLVM IR translation registration.
- `add_mlir_library(MLIRMlirOptMain ... EXCLUDE_FROM_LIBMLIR)` creates a reusable but not libMLIR-included main library.
- `add_mlir_tool(mlir-opt ... SUPPORT_PLUGINS)` creates the executable.
- `export_executable_symbols_for_plugins` enables plugin symbol visibility.

## Control flow
CMake gathers optional test libraries, declares production libraries, builds the main library, builds the executable, links both to appropriate libraries, updates compile flags, checks link libraries, and exports plugin symbols.

## Dependencies
It depends on a broad set of MLIR libraries. Test-enabled builds depend on many test libraries and optionally `MLIRTestRewrite` when PDL-in-pattern matching is enabled.

## Integration points
This file is central to MLIR testing and tooling: `mlir-opt` is the main pass-pipeline driver used by many tests. It also supports external pass/plugin workflows via exported symbols.

## Risks
The long test library list must stay synchronized with declarations in `mlir-opt.cpp`; missing a library causes unresolved registration symbols. Static command-line options are intentionally kept out of `libMLIR.so`, so moving the source into shared-library aggregation would be risky.

## Test/build signals
Successful build creates `mlir-opt`, `MLIRMlirOptMain`, and plugin-support symbol exports. Test-enabled builds should link all referenced test registration functions.
