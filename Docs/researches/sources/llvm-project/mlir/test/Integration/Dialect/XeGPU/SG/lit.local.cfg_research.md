# Research: sources/llvm-project/mlir/test/Integration/Dialect/XeGPU/SG/lit.local.cfg

## Purpose
This lit config gates XeGPU subgroup integration tests on XeVM and Level Zero support.

## Important APIs/Data Structures
It checks `config.run_xevm_tests` and `config.enable_levelzero_runner`.

## Control Flow
If either required flag is false, it sets `config.unsupported = True`.

## Dependencies
It depends on the MLIR lit site configuration for XeVM and Level Zero.

## Integration Points
It ensures subgroup-level XeGPU tests only run in environments that can execute XeVM GPU tests.

## Risks
The gate is all-or-nothing for the directory and cannot express per-test hardware feature differences.

## Test/Build Signals
Lit runs the directory only when both required flags are true.
