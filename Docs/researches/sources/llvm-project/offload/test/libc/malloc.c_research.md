# Research: sources/llvm-project/offload/test/libc/malloc.c

## Purpose
Checks focused OpenMP offload behavior for malloc, using lit directives and source-level assertions/output as the oracle.

## Important APIs/Data Structures
- OpenMP directives include: `#pragma omp declare target to(malloc)`; `#pragma omp declare target to(free)`; `#pragma omp target map(from : d_x)`; `#pragma omp target is_device_ptr(d_x) map(from : h_x)`; `#pragma omp target is_device_ptr(d_x)`; `#pragma omp target teams num_teams(64)`.
- Local functions/classes of interest: `main`.
- Included headers/inputs: `<stdio.h>`, `<stdlib.h>`.

## Control Flow
lit compiles and/or runs the file using its `RUN:` directives, then FileCheck or exit status validates behavior. Execution enters OpenMP target code, maps data or pointers, performs device-side work, and returns results to host checks. Printed diagnostics or `PASS` lines provide FileCheck-visible signals.

## Dependencies
- Direct source dependencies are the included headers or input files listed above.
- Depends on lit substitutions from the offload test configuration.
- Feature requirements, exclusions, or expected failures in comments determine where it runs.

## Integration Points
- Part of device libc/RPC coverage.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Feature requirements can skip coverage on systems without the advertised capability.
- Memory behavior depends on allocator kind, pointer association state, and host fallback semantics.
- Device libc behavior depends on RPC/server support and output ordering by backend.

## Test/Build Signals
- // RUN: %libomptarget-compile-run-and-check-generic
- // REQUIRES: libc
- // CHECK: PASS
