# Research: sources/llvm-project/mlir/test/Integration/Dialect/Vector/CPU/ArmSME/lit.local.cfg

## Purpose
This lit config gates Vector ArmSME CPU integration tests on ArmSME enablement and excludes Windows.

## Important APIs/Data Structures
It imports `sys`, reads `config.mlir_run_arm_sme_tests`, and sets `config.unsupported`.

## Control Flow
The directory is unsupported if ArmSME tests are disabled or if `sys.platform` is `win32`.

## Dependencies
It depends on CMake/lit feature propagation for `mlir_run_arm_sme_tests` and on host platform detection.

## Integration Points
This protects vector integration tests that require Arm SME hardware/emulation and JIT support.

## Risks
The directory-level gate may skip future tests that are less hardware-specific. It assumes the build flag sufficiently represents runtime support.

## Test/Build Signals
Tests run only with ArmSME tests enabled on a non-Windows platform.
