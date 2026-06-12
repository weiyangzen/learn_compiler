# Research: sources/llvm-project/mlir/test/Integration/GPU/CUDA/lit.local.cfg

## Purpose
This lit config gates CUDA GPU integration tests on CUDA runner availability and exposes the configured GPU compilation format.

## Important APIs/Data Structures
It reads `config.enable_cuda_runner`, `config.gpu_compilation_format`, and appends a `%gpu_compilation_format` substitution.

## Control Flow
If CUDA runner support is disabled, the directory is unsupported. Otherwise RUN lines can use `%gpu_compilation_format`.

## Dependencies
It depends on CMake/lit CUDA runtime configuration.

## Integration Points
This is the parent CUDA GPU integration gate used by tests that compile GPU code to formats such as fatbin.

## Risks
All CUDA integration tests below inherit this broad gate, while architecture-specific subdirectories add narrower gates.

## Test/Build Signals
The directory is runnable with CUDA runner enabled and provides `%gpu_compilation_format`.
