# Research: sources/llvm-project/offload/test/api/omp_env_vars.c

## Purpose
Checks focused OpenMP offload behavior for omp env vars, using lit directives and source-level assertions/output as the oracle.

## Important APIs/Data Structures
- OpenMP directives include: `#pragma omp target teams`; `#pragma omp parallel`.
- Local functions/classes of interest: `main`.

## Control Flow
lit compiles and/or runs the file using its `RUN:` directives, then FileCheck or exit status validates behavior. Execution enters OpenMP target code, maps data or pointers, performs device-side work, and returns results to host checks.

## Dependencies
- Depends on lit substitutions from the offload test configuration.
- Feature requirements, exclusions, or expected failures in comments determine where it runs.

## Integration Points
- Part of the offload API lit suite and validates public OpenMP or LLVM offload extension behavior.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Feature requirements can skip coverage on systems without the advertised capability.

## Test/Build Signals
- // RUN: %libomptarget-compile-generic
- // RUN: env OMP_NUM_TEAMS=1 OMP_TEAMS_THREAD_LIMIT=1 LIBOMPTARGET_INFO=16 \
- // RUN:   %libomptarget-run-generic 2>&1 | %fcheck-generic
- // REQUIRES: gpu
- // CHECK: Launching kernel ((KERNEL:.+_main_.+)) with (1,1,1) blocks and (1,1,1) threads
