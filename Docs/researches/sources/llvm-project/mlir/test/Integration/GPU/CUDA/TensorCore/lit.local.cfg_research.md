# Research: sources/llvm-project/mlir/test/Integration/GPU/CUDA/TensorCore/lit.local.cfg

## Purpose
This lit config gates CUDA TensorCore integration tests on the TensorCore test build flag.

## Important APIs/Data Structures
It imports `sys` and reads `config.mlir_run_cuda_tensor_core_tests`.

## Control Flow
If TensorCore tests are not enabled, the directory is marked unsupported.

## Dependencies
It depends on the CMake-derived `mlir_run_cuda_tensor_core_tests` flag.

## Integration Points
The file prevents TensorCore-specific GPU tests from running in CUDA configurations that did not opt in.

## Risks
The `sys` import is unused. The gate does not independently check CUDA runner availability, relying on parent configuration or the feature flag.

## Test/Build Signals
Tests run only when `mlir_run_cuda_tensor_core_tests` is true.
