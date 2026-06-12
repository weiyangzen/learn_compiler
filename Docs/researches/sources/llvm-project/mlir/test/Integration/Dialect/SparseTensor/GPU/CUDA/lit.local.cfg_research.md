# Research: sources/llvm-project/mlir/test/Integration/Dialect/SparseTensor/GPU/CUDA/lit.local.cfg

## Purpose
This lit config gates SparseTensor CUDA GPU integration tests on CUDA runner and SM80 test enablement, and exposes the configured GPU compilation format.

## Important APIs/Data Structures
It reads `config.enable_cuda_runner`, `config.mlir_run_cuda_sm80_tests`, and `config.gpu_compilation_format`, and appends a `%gpu_compilation_format` substitution.

## Control Flow
If CUDA runner support or SM80 testing is disabled, the directory is unsupported. Otherwise tests can use `%gpu_compilation_format`.

## Dependencies
It depends on CMake/lit CUDA configuration and GPU compilation format setup.

## Integration Points
This gates sparse tensor CUDA tests that require A100/SM80-oriented runtime support.

## Risks
The gate does not distinguish individual test requirements beyond SM80. Misconfigured compilation format can break multiple tests.

## Test/Build Signals
Tests run only when CUDA runner and SM80 tests are enabled, with `%gpu_compilation_format` available in RUN lines.
