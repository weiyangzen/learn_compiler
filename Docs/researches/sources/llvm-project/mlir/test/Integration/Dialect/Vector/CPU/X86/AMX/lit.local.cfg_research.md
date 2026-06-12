# Research: sources/llvm-project/mlir/test/Integration/Dialect/Vector/CPU/X86/AMX/lit.local.cfg

## Purpose
This lit config gates X86 AMX vector integration tests and configures `%lli` to run natively or through Intel SDE.

## Important APIs/Data Structures
It imports `sys`, reads `config.mlir_run_x86_amx_tests` and `config.intel_sde_executable`, sets `config.unsupported`, and appends a `%lli` substitution.

## Control Flow
The directory is unsupported if AMX tests are disabled or on Windows. If Intel SDE is configured, `%lli` becomes `<sde> -spr -- lli`; otherwise it is plain `lli`.

## Dependencies
It depends on AMX test enablement, optional Intel SDE, and host JIT/runtime support.

## Integration Points
RUN lines in the directory use `%lli` to execute LLVM IR either on native AMX-capable hardware or emulated Sapphire Rapids.

## Risks
Without SDE, tests assume native hardware can execute the requested AMX code. The SDE command is string-composed and depends on the `-spr` target matching test expectations.

## Test/Build Signals
Successful configuration exposes `%lli` as either `lli` or the SDE-wrapped command and marks the directory runnable only when AMX tests are enabled.
