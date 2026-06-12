# Research: sources/llvm-project/mlir/test/Integration/Dialect/Vector/CPU/ArmSVE/lit.local.cfg

## Purpose
This lit config gates Vector ArmSVE CPU integration tests on ArmSVE enablement and excludes Windows.

## Important APIs/Data Structures
It imports `sys`, reads `config.mlir_run_arm_sve_tests`, and mutates `config.unsupported`.

## Control Flow
If ArmSVE tests are not enabled, the directory is unsupported. It is also unsupported on `win32`.

## Dependencies
It depends on the CMake-derived `mlir_run_arm_sve_tests` flag and platform detection.

## Integration Points
It prevents ArmSVE-specific vector execution tests from running on unsupported configurations.

## Risks
The gate is broad and does not validate emulator availability directly. Incorrect feature propagation changes scheduling for all files below it.

## Test/Build Signals
The directory is eligible only when ArmSVE testing is enabled and the platform is not Windows.
