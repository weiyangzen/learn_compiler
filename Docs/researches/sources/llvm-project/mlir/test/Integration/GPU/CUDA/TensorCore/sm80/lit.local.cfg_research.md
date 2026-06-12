# Research: sources/llvm-project/mlir/test/Integration/GPU/CUDA/TensorCore/sm80/lit.local.cfg

## Purpose
This lit config gates SM80 TensorCore CUDA tests on CUDA runner and SM80 test enablement.

## Important APIs/Data Structures
It checks `config.enable_cuda_runner` and `config.mlir_run_cuda_sm80_tests`.

## Control Flow
If either required flag is false, the directory is marked unsupported.

## Dependencies
It depends on CUDA runner configuration and the SM80 test flag.

## Integration Points
This narrows TensorCore tests to A100/SM80-capable environments.

## Risks
The feature gate is coarse and assumes SM80 enablement corresponds to actual hardware or emulation availability.

## Test/Build Signals
The directory runs only when CUDA runner and SM80 tests are enabled.
