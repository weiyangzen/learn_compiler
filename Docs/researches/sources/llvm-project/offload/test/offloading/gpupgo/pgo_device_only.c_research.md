# Research: sources/llvm-project/offload/test/offloading/gpupgo/pgo_device_only.c

## Purpose
This file is a lit regression test for device-only profile generation for OpenMP target execution.

## Important APIs and Data Structures
- Key directives: `target`
- Local functions: `int test1(int a) { return a / 2; }`; `int test2(int a) { return a * 2; }`; `int main() {`

## Control Flow
The test compiles with profile-generation flags, runs one offloaded target computation to emit raw profile data, merges the profile with `%profdata`, and inspects the resulting function counters. The program body is minimal; most control flow is in the lit RUN pipeline.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-generic`, `%basename_t`, `%libomptarget-run-generic`, `%profdata`, `%target_triple`, `%fcheck-generic`.

## Integration Points
Integrates Clang OpenMP device compilation, libomptarget execution, LLVM profile runtime emission, `%profdata merge`, and `%profdata show` counter inspection.

## Risks
- Profile file naming, atomic counter updates, and host/device profile merging can be target- or runtime-sensitive.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-generic -fcreate-profile \` | `-Xarch_device -fprofile-generate` | `env LLVM_PROFILE_FILE=%basename_t.llvm.profraw \` | `%libomptarget-run-generic 2>&1` | `%profdata show --all-functions --counts \` | `%target_triple.%basename_t.llvm.profraw | \` plus 8 more RUN steps.
- Required features: `amdgpu`, `pgo`.
- Pass/fail is primarily the process exit status and any lit-level command failure.
