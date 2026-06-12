# Research: sources/llvm-project/offload/test/offloading/host_as_target.c

## Purpose
This file is a lit regression test for host fallback and initial-device behavior for OpenMP target, target data, and teams constructs. Local source comments describe the scenario as: Check that specifying device as omp_get_initial_device(): - Doesn't cause the runtime to fail. - Offloads code to the host.

## Important APIs and Data Structures
- Includes: `#include <omp.h>`, `#include <stdio.h>`
- OpenMP/OMPT runtime symbols: `omp_get_default_device`, `omp_get_initial_device`, `omp_is_initial_device`, `omp_set_default_device`
- Key directives: `target device(Dev) map(from : DV)`; `target enter data map(to : X)`; `target device(DevInit) map(always, tofrom : X)`; `target teams device(DevInit) num_teams(1) map(always, tofrom : X)`; `target teams device(DevInit) num_teams(1)`; `distribute`; `target data device(DevInit) map(always, tofrom : X)`; `target enter data device(DevInit) map(always, to : X)`
- Local functions: `static void check(char *X, int Dev) {`; `int main(void) {`

## Control Flow
The entry point initializes small scalar or array inputs, executes the OpenMP offload/directive sequence (target device(Dev) map(from : DV), target enter data map(to : X), target device(DevInit) map(always, tofrom : X), target teams device(DevInit) num_teams(1) map(always, tofrom), then validates host-visible output through assertions, `printf` lines, or FileCheck expectations.

## Dependencies
- LLVM lit offload substitutions: `%libomptarget-compile-run-and-check-generic`.
- Header dependencies come from `#include <omp.h>`, `#include <stdio.h>`.

## Integration Points
Integrates a focused OpenMP language construct with Clang offload compilation, libomptarget mapping/launch behavior, target plugin execution, and LLVM lit/FileCheck validation.

## Risks
- The main risk is a regression in lowering, mapping, or runtime synchronization that still compiles but changes the expected FileCheck output or final scalar values.

## Test/Build Signals
- RUN pipeline: `%libomptarget-compile-run-and-check-generic`.
- FileCheck/output signals include `CHECK: host X = h`; `CHECK-NEXT: device X = d`; `CHECK-NEXT: omp_is_initial_device() = 1`; `CHECK-NEXT: host X = h`.
