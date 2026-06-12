# Research: sources/llvm-project/mlir/test/Integration/GPU/CUDA/sm90/lit.local.cfg

## Purpose
This lit config gates CUDA SM90 integration tests on CUDA runner and SM90 test enablement.

## Important APIs/Data Structures
It checks `config.enable_cuda_runner` and `config.mlir_run_cuda_sm90_tests`.

## Control Flow
If either required flag is false, it marks the directory unsupported.

## Dependencies
It depends on CUDA runner setup and the CMake-derived SM90 test flag.

## Integration Points
The file gates Hopper-specific CUDA integration tests.

## Risks
The flag does not by itself prove that an SM90 device is present at runtime; it reflects the configured test environment.

## Test/Build Signals
The directory runs only with CUDA runner and SM90 tests enabled.
