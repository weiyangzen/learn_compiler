# Research: sources/llvm-project/offload/test/offloading/malloc.c

## Purpose
This file is a lit regression test for device-side `malloc` use inside target teams distribute parallel loops. Local source comments describe the scenario as: Allocate ~160 KiB on the device.

## Important APIs and Data Structures
- Includes: `#include <stdio.h>`, `#include <stdlib.h>`
- Key directives: `target map(from : DP)`; `target teams distribute parallel for num_teams(Teams) \`
- Local functions: `int main() {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (target map(from : DP), target teams distribute parallel for num_teams(Teams)       , target teams distribute parallel for num_teams(Teams)       ), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-generic`, `%libomptarget-run-generic`, `%libomptarget-compileopt-generic`.
- Header dependencies come from `#include <stdio.h>`, `#include <stdlib.h>`.

## Integration Points
Integrates a focused OpenMP language construct with Clang offload compilation, libomptarget mapping/launch behavior, target plugin execution, and LLVM lit/FileCheck validation.

## Risks
- Reduction lowering can fail through incorrect privatization, identity initialization, or combination across teams and threads.
- Allocation tests are sensitive to pointer kind, device number, and runtime ownership rules.
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-generic && %libomptarget-run-generic` | `%libomptarget-compileopt-generic && %libomptarget-run-generic`.
- Unsupported configurations: `intelgpu`.
- FileCheck/output signals include `CHECK: Sum: 6860800`.
