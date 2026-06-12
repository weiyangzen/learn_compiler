# Research: sources/llvm-project/mlir/test/Integration/GPU/CUDA/sm90/python/lit.local.cfg

## Purpose
This lit config gates SM90 CUDA Python integration tests on CUDA runner and SM90 test enablement.

## Important APIs/Data Structures
It reads `config.enable_cuda_runner` and `config.mlir_run_cuda_sm90_tests`.

## Control Flow
The directory is unsupported unless both CUDA runner support and SM90 testing are enabled.

## Dependencies
It depends on CUDA runtime configuration, SM90 test configuration, and parent Python test setup.

## Integration Points
It controls Python-based Hopper integration tests such as the generated matmul test.

## Risks
It does not explicitly check Python bindings; that must be provided by broader test configuration or test dependencies.

## Test/Build Signals
SM90 Python tests are discoverable only when both required flags are true.
