# Research: sources/llvm-project/mlir/test/Integration/Dialect/XeGPU/WG/lit.local.cfg

## Purpose
This lit config gates XeGPU workgroup integration tests on XeVM testing and Level Zero runner availability.

## Important APIs/Data Structures
It uses `config.run_xevm_tests`, `config.enable_levelzero_runner`, and `config.unsupported`.

## Control Flow
The directory is marked unsupported when either XeVM tests or Level Zero runner support is disabled.

## Dependencies
It depends on CMake/lit feature flags for XeVM and Level Zero.

## Integration Points
It protects workgroup-level XeGPU integration tests from running without the required Intel GPU execution stack.

## Risks
The checks do not validate device presence beyond the configured booleans.

## Test/Build Signals
Tests are discoverable only when both `run_xevm_tests` and `enable_levelzero_runner` are true.
