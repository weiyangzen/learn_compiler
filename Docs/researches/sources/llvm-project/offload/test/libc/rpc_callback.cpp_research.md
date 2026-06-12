# Research: sources/llvm-project/offload/test/libc/rpc_callback.cpp

## Purpose
Checks libc/RPC callback behavior between device execution and host services.

## Important APIs/Data Structures
- Runtime/OpenMP APIs observed: `omp_get_thread_num`, `__tgt_register_rpc_callback`.
- OpenMP directives include: `#pragma omp declare target to(client) device_type(nohost)`; `#pragma omp begin declare variant match(device = {kind(gpu)})`; `#pragma omp end declare variant`; `#pragma omp target`; `#pragma omp parallel num_threads(32)`.
- Local functions/classes of interest: `main`, `foo`, `void_fn`, `writeback_fn`, `sum_const`, `c_string`, `empty`, `divergent`, `sum_array`, `handleOpcodesImpl`, `handleOpcodes`.
- Included headers/inputs: `<assert.h>`, `<omp.h>`, `<stdint.h>`, `<stdio.h>`, `<string.h>`, `<../../libc/shared/rpc.h>`, `<../../libc/shared/rpc_dispatch.h>`.

## Control Flow
lit compiles and/or runs the file using its `RUN:` directives, then FileCheck or exit status validates behavior. Execution enters OpenMP target code, maps data or pointers, performs device-side work, and returns results to host checks. The code calls the observed OpenMP/offload APIs and compares return values, pointer mappings, copied data, or side effects against expected values. Assertions provide hard failure points for incorrect behavior. Printed diagnostics or `PASS` lines provide FileCheck-visible signals.

## Dependencies
- Direct source dependencies are the included headers or input files listed above.
- Depends on lit substitutions from the offload test configuration.
- Feature requirements, exclusions, or expected failures in comments determine where it runs.

## Integration Points
- Part of device libc/RPC coverage.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Feature requirements can skip coverage on systems without the advertised capability.
- Device libc behavior depends on RPC/server support and output ordering by backend.

## Test/Build Signals
- // RUN: %libomptarget-compilexx-generic -fopenmp-cuda-mode
- // RUN: %libomptarget-run-generic
- // REQUIRES: libc
- // REQUIRES: gpu
- // CHECK: PASS
