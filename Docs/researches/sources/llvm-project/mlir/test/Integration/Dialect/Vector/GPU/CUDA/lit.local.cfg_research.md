# Research: sources/llvm-project/mlir/test/Integration/Dialect/Vector/GPU/CUDA/lit.local.cfg

## Purpose
This lit config gates Vector CUDA GPU integration tests on CUDA runner availability.

## Important APIs/Data Structures
It reads `config.enable_cuda_runner` and sets `config.unsupported`.

## Control Flow
If CUDA runner support is disabled, all tests in the directory are marked unsupported.

## Dependencies
It depends on CMake/lit CUDA runner configuration.

## Integration Points
The gate prevents CUDA vector integration tests from running in builds without GPU runtime support.

## Risks
It is a broad directory-level gate and does not account for more specific GPU architecture requirements.

## Test/Build Signals
The directory runs only when `enable_cuda_runner` is true.
