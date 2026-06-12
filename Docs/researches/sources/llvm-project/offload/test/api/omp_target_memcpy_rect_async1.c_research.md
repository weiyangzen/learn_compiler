# Research: sources/llvm-project/offload/test/api/omp_target_memcpy_rect_async1.c

## Purpose
Checks focused OpenMP offload behavior for omp target memcpy rect async1, using lit directives and source-level assertions/output as the oracle.

## Important APIs/Data Structures
- Runtime/OpenMP APIs observed: `omp_get_default_device`, `omp_get_initial_device`, `omp_get_num_devices`, `omp_target_alloc`, `omp_target_memcpy_rect_async`, `omp_target_memcpy`, `omp_target_free`.
- OpenMP directives include: `#pragma omp taskwait`.
- Local functions/classes of interest: `main`.
- Included headers/inputs: `<omp.h>`, `<stdio.h>`, `<stdlib.h>`.

## Control Flow
lit compiles and/or runs the file using its `RUN:` directives, then FileCheck or exit status validates behavior. The code calls the observed OpenMP/offload APIs and compares return values, pointer mappings, copied data, or side effects against expected values.

## Dependencies
- Direct source dependencies are the included headers or input files listed above.
- Depends on lit substitutions from the offload test configuration.

## Integration Points
- Part of the offload API lit suite and validates public OpenMP or LLVM offload extension behavior.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Async behavior is sensitive to event ordering and host/device visibility timing.
- Memory behavior depends on allocator kind, pointer association state, and host fallback semantics.

## Test/Build Signals
- // RUN: %libomptarget-compile-and-run-generic
