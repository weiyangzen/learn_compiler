# Research: sources/llvm-project/mlir/cmake/modules/MLIRCheckHardwareFeatures.cmake

## Purpose
Defines CMake helpers for detecting Linux hardware capabilities and enforcing emulator configuration for MLIR end-to-end tests.

## Important APIs/Data Structures
`check_hwcap(hwcap_spec, output)` and `check_emulator(mlir_e2e_tests, hwcap_spec, emulator_exec)`.

## Control Flow
`check_hwcap` generates a small C program using `getauxval`, compiles and runs it with `try_run`, and propagates the result. `check_emulator` skips disabled test groups, checks the needed capability, and errors if hardware is missing and no emulator executable is configured.

## Dependencies
Depends on Linux headers `asm/hwcap.h` and `sys/auxv.h`, CMake `try_run`, and MLIR test configuration variables.

## Integration Points
Used when configuring MLIR integration/e2e tests for architecture features such as SVE/SME that may need emulation.

## Risks
The helpers are Linux-specific and compile/run tests are not cross-compilation friendly. The result convention follows program exit status, so callers must interpret it carefully.

## Test/Build Signals
Signals are CMake status messages showing capability support and fatal configuration errors when required emulators are missing.
