# Research: sources/llvm-project/mlir/test/python/lit.local.cfg

## Purpose
This lit configuration controls execution of the MLIR Python test directory.

## Important APIs/Data Structures
It mutates `config.environment`, `config.unsupported`, and `config.excludes`. Specifically it sets `ASAN_OPTIONS=detect_leaks=0`, marks the directory unsupported when Python bindings are disabled, and excludes `python_test_ops.td`.

## Control Flow
Lit evaluates the file during test discovery. Environment options are set first, then the whole directory is disabled if `config.enable_bindings_python` is false, and finally the TableGen source is excluded from direct execution.

## Dependencies
It depends on lit's `config` object and on the build configuration exposing `enable_bindings_python`.

## Integration Points
The file gates all Python tests in this directory and disables leak detection that is not actionable for these binding tests under ASAN.

## Risks
If the unsupported gate is wrong, Python tests may run without bindings and fail noisily. If leak detection is re-enabled, process-level reports may obscure functional regressions.

## Test/Build Signals
The signal is lit discovery and execution behavior: tests run only when Python bindings are enabled, with ASAN leak detection disabled for this directory.
