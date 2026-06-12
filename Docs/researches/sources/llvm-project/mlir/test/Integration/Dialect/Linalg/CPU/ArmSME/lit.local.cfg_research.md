# Research: sources/llvm-project/mlir/test/Integration/Dialect/Linalg/CPU/ArmSME/lit.local.cfg

## Purpose
This lit config gates Linalg ArmSME CPU integration tests on the ArmSME build flag and excludes Windows where JIT is unavailable.

## Important APIs/Data Structures
It imports `sys`, reads `config.mlir_run_arm_sme_tests`, and assigns `config.unsupported`.

## Control Flow
The directory is unsupported if ArmSME tests are not enabled. It is also unsupported on `win32`.

## Dependencies
It depends on the CMake-derived lit flag `mlir_run_arm_sme_tests` and Python platform detection.

## Integration Points
This config protects ArmSME-specific Linalg integration tests from running on unsupported hosts or builds.

## Risks
It gates at directory granularity, so any future generic tests placed here inherit the same restrictions.

## Test/Build Signals
The directory runs only with `mlir_run_arm_sme_tests` true and non-Windows platform.
