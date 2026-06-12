# Research: sources/llvm-project/mlir/test/Integration/Dialect/Linalg/CPU/ArmSVE/lit.local.cfg

## Purpose
This lit config gates Linalg ArmSVE CPU integration tests and excludes auxiliary TableGen inputs.

## Important APIs/Data Structures
It imports `sys`, reads `config.mlir_run_arm_sve_tests`, assigns `config.unsupported`, and sets `config.excludes = ["td"]`.

## Control Flow
If ArmSVE tests are not enabled, the directory is unsupported. Windows is also unsupported due to lack of JIT support. The `td` child directory is excluded from discovery.

## Dependencies
It depends on the CMake/lit `mlir_run_arm_sve_tests` flag and platform detection.

## Integration Points
It gates ArmSVE-specific Linalg integration tests and keeps helper TableGen sequences out of test discovery.

## Risks
The `config.excludes` assignment may override inherited excludes. Hardware/emulator readiness is represented only by the boolean flag.

## Test/Build Signals
The directory runs when ArmSVE tests are enabled on a non-Windows platform, with `td` skipped.
