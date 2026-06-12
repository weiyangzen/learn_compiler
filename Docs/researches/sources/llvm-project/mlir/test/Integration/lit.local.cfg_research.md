# Research: sources/llvm-project/mlir/test/Integration/lit.local.cfg

## Purpose
Configures the MLIR integration-test subtree, including global enablement and AArch64 runner substitutions for native or emulated execution.

## Important APIs and Data Structures
Uses LIT's `config` object and `llvm_config.use_llvm_tool`. Defines helper functions `configure_aarch64_mcr_cmd` and `configure_aarch64_mlir_utils`, and appends substitutions such as `%mcr_aarch64_cmd`, `%native_mlir_runner_utils`, `%native_mlir_c_runner_utils`, `%native_mlir_arm_runner_utils`, and `%native_arm_sme_abi_shlib`.

## Control Flow
The file first marks the directory unsupported when integration tests are disabled. It then builds an AArch64 `mlir-runner` command, optionally wrapping it in an emulator command and optionally resolving an absolute `mlir-runner` path for cross-execution. It also selects either emulator-provided runtime utility libraries or the normal MLIR library directory, then registers all substitutions.

## Dependencies
Depends on `lit.llvm.llvm_config` and many build-time `config` fields: integration-test enablement, SVE/SME toggles, emulator executable/options, emulator-specific runner and utility-library locations, MLIR tool/lib directories, shared-library suffixes, and optional SME ABI routines.

## Integration Points
This file feeds substitutions used by lower-level integration tests, especially AArch64/SVE/SME tests that need to run under qemu, armie, or a native runner. It is the parent configuration that GPU and other integration subdirectories inherit from unless they override support status.

## Risks
Misconfigured emulator paths can silently change which binary or libraries are used. If SVE tests are disabled while SME emulation is enabled, comments note that some SVE-specific SparseTensor RUN lines may still execute under emulation. Library substitutions must match the target architecture when cross-running.

## Test and Build Signals
The observable test signal is whether LIT marks the directory supported and expands the registered substitutions into valid runner/library paths. Tests using `%mcr_aarch64_cmd` and `%native_*` substitutions exercise this configuration.
