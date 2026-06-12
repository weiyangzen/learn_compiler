# Research: sources/llvm-project/mlir/test/Examples/standalone/lit.local.cfg

## Purpose
This lit config prepares substitutions and feature flags for the standalone MLIR example tests and disables them under sanitizers that need extra setup.

## Important APIs/Data Structures
It inspects `config.available_features`, mutates `config.unsupported`, appends substitutions for CMake, generator, host compilers, compiler launchers, libc++ enablement, MLIR CMake directory, object root, linker, and build type, and adds features for non-shared-libs builds and Python bindings.

## Control Flow
The file first marks the directory unsupported if `asan`, `msan`, or `ubsan` is present. It then registers `%cmake_exe`, `%cmake_generator`, `%host_cxx`, `%host_cc`, `%hostc_compiler_launcher`, `%hostcxx_compiler_launcher`, `%enable_libcxx`, `%mlir_cmake_dir`, `%mlir_obj_root`, `%llvm_use_linker`, and `%cmake_build_type`. Finally, it adds feature markers based on shared-library and Python-binding configuration.

## Dependencies
It depends on the lit site configuration populated by the top-level MLIR CMake test setup.

## Integration Points
Standalone example tests use these substitutions to configure and build out-of-tree MLIR projects against the just-built MLIR CMake package.

## Risks
The file disables under sanitizers broadly, which may hide issues in standalone examples. Missing or malformed substitutions can break CMake invocation in downstream tests.

## Test/Build Signals
Successful tests consume the `%cmake_*`, `%host_*`, and `%mlir_*` substitutions and may condition on `non-shared-libs-build` or `bindings-python` features.
