# Research: sources/llvm-project/mlir/tools/mlir-linalg-ods-gen/CMakeLists.txt

## Purpose
This CMake file builds `mlir-linalg-ods-yaml-gen`, a host-capable generator for Linalg ODS and C++ from YAML descriptions, and configures the helper script that refreshes core named op YAML.

## Important APIs/data structures
- `add_mlir_tool(mlir-linalg-ods-yaml-gen ...)` declares the generator.
- `target_link_libraries` links `MLIRIR`, `MLIRSupport`, and `MLIRParser`.
- `setup_host_tool` exposes host-tool variables for generator use.
- `configure_file` materializes `update_core_linalg_named_ops.sh` into the tools build directory.

## Control flow
CMake creates the tool, updates compile flags, sets up host-tool indirection, optionally adds a host target when the host executable differs from the target executable, and configures the update script.

## Dependencies
It depends on MLIR CMake helpers, LLVM components `Core` and `Support`, and Python/CMake substitutions used by the shell script template.

## Integration points
The file supports generated Linalg named-op maintenance. Host-tool handling matters for build-time generation, while the configured shell script connects the built Python package to the checked-in YAML source.

## Risks
Cross-compilation depends on the host-tool branch being correct. If the Python bindings are not built, the configured update script will fail at runtime rather than during CMake configuration.

## Test/build signals
Successful build produces `mlir-linalg-ods-yaml-gen`. Successful configuration emits `update_core_linalg_named_ops.sh` under the MLIR tools directory with substituted paths.
