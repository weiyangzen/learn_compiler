# Research: sources/llvm-project/mlir/test/Integration/GPU/SPIRV/lit.local.cfg

## Purpose
This LIT local configuration gates the MLIR GPU SPIR-V CPU integration tests so they only run on builds with the corresponding runner enabled.

## Important APIs and Data Structures
The file uses the LIT `config` object, specifically `config.enable_spirv_cpu_runner`. It has no extra substitution beyond the support flag.

## Control Flow
At configuration load time, the script checks the runner flag. If the required capability is not present, it sets `config.unsupported = True`, which causes tests in this directory to be reported as unsupported rather than failing at execution time.

## Dependencies
The configuration depends on CMake-populated LIT fields for the SPIR-V CPU runner. For ROCm it additionally depends on a concrete test chipset value so RUN lines can target the expected GPU architecture.

## Integration Points
The file sits at the boundary between build configuration and device-specific integration tests. It prevents SPIR-V CPU test cases from reaching `mlir-runner` or backend runtime tools when the runner is absent.

## Risks
A stale or incorrectly populated runner flag can hide valid tests or let unsupported tests execute on a bot. For hardware-backed runners, the configuration may pass while the actual device/runtime environment is still missing or incompatible.

## Test and Build Signals
The visible signal is LIT support status for this subdirectory. When enabled, the directory's RUN lines should execute; when disabled, tests should be cleanly unsupported.
