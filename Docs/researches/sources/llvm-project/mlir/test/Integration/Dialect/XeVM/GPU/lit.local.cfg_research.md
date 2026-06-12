# Research: sources/llvm-project/mlir/test/Integration/Dialect/XeVM/GPU/lit.local.cfg

## Purpose
This lit config gates XeVM GPU integration tests on XeVM test enablement and Level Zero runner support.

## Important APIs/Data Structures
It reads `config.run_xevm_tests` and `config.enable_levelzero_runner`.

## Control Flow
If XeVM tests are disabled or Level Zero runner is unavailable, the directory is marked unsupported.

## Dependencies
It depends on the MLIR test configuration for Intel XeVM/Level Zero execution.

## Integration Points
This is the GPU-level gate for XeVM integration tests.

## Risks
The config assumes the two flags are sufficient to indicate runtime readiness.

## Test/Build Signals
Lit runs this directory only when both flags are enabled.
