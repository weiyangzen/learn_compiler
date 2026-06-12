# Research: sources/llvm-project/offload/test/offloading/schedule.c

## Purpose
This file is a lit regression test for scheduled target loop execution and result validation.

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`, `#include <stdlib.h>`
- OpenMP/OMPT runtime symbols: `omp_get_wtime`
- Key directives: `target teams map(from : output[0 : size]) num_teams(nteams) \`; `parallel for ordered schedule(dynamic)`; `ordered`; `parallel for schedule(dynamic)`
- Local functions: `int ordered_example(int lb, int ub, int stride, int nteams) {`; `int NO_order_example(int lb, int ub, int stride, int nteams) {`; `int main() {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (target teams map(from : output[0 : size]) num_teams(nteams) , parallel for ordered schedule(dynamic), ordered, target teams map(from : output[0 : size]) num_teams(nteams) ), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-generic`, `%libomptarget-run-generic`, `%fcheck-generic`.
- Header dependencies come from `#include <omp.h>`, `#include <stdio.h>`, `#include <stdlib.h>`.

## Integration Points
Integrates a focused OpenMP language construct with Clang offload compilation, libomptarget mapping/launch behavior, target plugin execution, and LLVM lit/FileCheck validation.

## Risks
- Allocation tests are sensitive to pointer kind, device number, and runtime ownership rules.
- Target-specific gates in the RUN metadata indicate known backend limitations or expected failures.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-generic && %libomptarget-run-generic 2>&1 | %fcheck-generic`.
- Required features: `amdgcn-amd-amdhsa`.
- Unsupported configurations: `aarch64-unknown-linux-gnu`, `x86_64-unknown-linux-gnu`, `s390x-ibm-linux-gnu`.
- FileCheck/output signals include `CHECK: test no order OK`; `CHECK: test ordered OK`.
