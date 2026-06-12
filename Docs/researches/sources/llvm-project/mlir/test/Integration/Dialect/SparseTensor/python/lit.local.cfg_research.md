# Research: sources/llvm-project/mlir/test/Integration/Dialect/SparseTensor/python/lit.local.cfg

## Purpose
This lit config prepares SparseTensor Python integration tests by disabling ASAN leak detection and requiring MLIR Python bindings.

## Important APIs/Data Structures
It mutates `config.environment["ASAN_OPTIONS"]` and checks `config.enable_bindings_python`.

## Control Flow
The file sets `ASAN_OPTIONS` to `detect_leaks=0`. If Python bindings are not enabled, it marks the directory unsupported.

## Dependencies
It depends on lit's environment dictionary and the CMake-derived `enable_bindings_python` flag.

## Integration Points
The Python SparseTensor tests build and JIT MLIR modules through Python bindings, so this is their directory-level feature gate.

## Risks
Overwriting `ASAN_OPTIONS` may discard other ASAN settings. Leak detection is disabled for the entire directory to avoid Python runtime noise.

## Test/Build Signals
Tests in the directory run only with Python bindings enabled, and ASAN leak checks are suppressed.
