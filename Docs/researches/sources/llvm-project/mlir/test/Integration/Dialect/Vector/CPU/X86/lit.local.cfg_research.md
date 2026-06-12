# Research: sources/llvm-project/mlir/test/Integration/Dialect/Vector/CPU/X86/lit.local.cfg

## Purpose
This lit config gates X86 vector CPU integration tests and configures `%lli` for native or Intel SDE execution.

## Important APIs/Data Structures
It reads `config.mlir_run_x86_tests` and `config.intel_sde_executable`, checks `sys.platform`, and appends a `%lli` substitution.

## Control Flow
The directory is unsupported if X86 tests are disabled or the platform is Windows. If SDE is configured, `%lli` expands to `<sde> -tgl -- lli`; otherwise it expands to `lli`.

## Dependencies
It depends on the X86 test build flag, optional Intel SDE, and lit substitution support.

## Integration Points
Vector X86 integration test RUN lines use `%lli` to execute generated LLVM IR under native or emulated Tiger Lake settings.

## Risks
The SDE target option is hard-coded to `-tgl`. Native execution may fail on hosts lacking required CPU features if the top-level feature flag is set too broadly.

## Test/Build Signals
The directory runs with `mlir_run_x86_tests` true on non-Windows, and `%lli` is available.
