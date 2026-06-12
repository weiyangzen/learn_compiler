# Research: sources/llvm-project/mlir/examples/standalone/test/python/lit.local.cfg

## Purpose
Enables Python tests in the standalone test suite only when MLIR Python bindings are configured.

## Important APIs/Data Structures
Adds `.py` to `config.suffixes` and sets `config.unsupported` when `config.enable_bindings_python` is false.

## Control Flow
On entering the Python test directory, lit extends suffix discovery and marks the directory unsupported if bindings are disabled.

## Dependencies
Depends on parent lit config and the generated `enable_bindings_python` boolean.

## Integration Points
Controls discovery of `smoketest.py` under the standalone test suite.

## Risks
If the CMake dependency list and lit feature flag diverge, tests may be discovered without built Python modules.

## Test/Build Signals
Python tests are listed only in bindings-enabled builds.
