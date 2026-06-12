# Research: sources/llvm-project/mlir/test/Integration/Dialect/SparseTensor/GPU/CUDA/sm80-lt/lit.local.cfg

## Purpose
This lit config gates SparseTensor CUDA structured-sparsity tests that require SM80 and cuSparseLt-style support.

## Important APIs/Data Structures
It checks `config.enable_cuda_runner`, `config.mlir_run_cuda_sm80_tests`, and `config.mlir_run_cuda_sm80_lt_tests`.

## Control Flow
If any required CUDA/SM80/SM80-LT feature flag is false, the directory is marked unsupported.

## Dependencies
It depends on CMake-derived CUDA runner and SM80-LT feature variables.

## Integration Points
It narrows the parent CUDA sparse tensor gate for tests requiring structured sparsity or SM80-LT support.

## Risks
All files in this subdirectory inherit the same strict feature requirements.

## Test/Build Signals
Lit runs this subdirectory only with CUDA runner, SM80, and SM80-LT testing enabled.
