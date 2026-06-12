# Research: sources/llvm-project/offload/test/api/omp_host_call.c

## Purpose
Checks host-call support from device execution through the offload runtime.

## Important APIs/Data Structures
- Runtime/OpenMP APIs observed: `omp_host_call`, `omp_is_initial_device`, `omp_get_thread_num`, `omp_get_team_num`, `llvm_omp_host_call`, `__llvm_omp_host_call`.
- OpenMP directives include: `#pragma omp begin declare variant match(device = {kind(gpu)})`; `#pragma omp declare target to(__llvm_omp_host_call) device_type(nohost)`; `#pragma omp end declare variant`; `#pragma omp begin declare variant match(device = {kind(cpu)})`; `#pragma omp declare target to(fn_ptr)`; `#pragma omp target update to(fn_ptr)`.
- Local functions/classes of interest: `__llvm_omp_host_call`, `foo`, `main`.
- Included headers/inputs: `<assert.h>`, `<omp.h>`, `<stdio.h>`.

## Control Flow
lit compiles and/or runs the file using its `RUN:` directives, then FileCheck or exit status validates behavior. Execution enters OpenMP target code, maps data or pointers, performs device-side work, and returns results to host checks. The code calls the observed OpenMP/offload APIs and compares return values, pointer mappings, copied data, or side effects against expected values. Assertions provide hard failure points for incorrect behavior. Printed diagnostics or `PASS` lines provide FileCheck-visible signals.

## Dependencies
- Direct source dependencies are the included headers or input files listed above.
- Depends on lit substitutions from the offload test configuration.
- Feature requirements, exclusions, or expected failures in comments determine where it runs.

## Integration Points
- Part of the offload API lit suite and validates public OpenMP or LLVM offload extension behavior.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Backend exclusions mean behavior is intentionally not portable across all targets.

## Test/Build Signals
- // RUN: %libomptarget-compile-run-and-check-generic
- // UNSUPPORTED: intelgpu
- // CHECK-DAG: Thread: 0, Block: 0
- // CHECK-DAG: Thread: 1, Block: 0
- // CHECK-DAG: Thread: 0, Block: 1
- // CHECK-DAG: Thread: 1, Block: 1
- // CHECK-DAG: Thread: 0, Block: 2
- // CHECK-DAG: Thread: 1, Block: 2
- // CHECK-DAG: Thread: 0, Block: 3
- // CHECK-DAG: Thread: 1, Block: 3
