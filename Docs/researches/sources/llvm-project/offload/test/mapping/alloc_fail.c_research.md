# Research: sources/llvm-project/offload/test/mapping/alloc_fail.c

## Purpose
Checks target mapping allocation failure behavior and diagnostics.

## Important APIs/Data Structures
- OpenMP directives include: `#pragma omp target data map(alloc : arr[0 : 2])`; `#pragma omp target data map(alloc : arr[1 : 2])`.
- Local functions/classes of interest: `main`.

## Control Flow
lit compiles and/or runs the file using its `RUN:` directives, then FileCheck or exit status validates behavior. Execution enters OpenMP target code, maps data or pointers, performs device-side work, and returns results to host checks.

## Dependencies
- Depends on lit substitutions from the offload test configuration.

## Integration Points
- Part of target data mapping coverage.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Memory behavior depends on allocator kind, pointer association state, and host fallback semantics.

## Test/Build Signals
- // RUN: %libomptarget-compile-generic
- // RUN: %libomptarget-run-fail-generic 2>&1 \
- // RUN: | %fcheck-generic
- // CHECK: omptarget message: explicit extension not allowed: host address specified is 0x{{.*}} (8 bytes), but device allocation maps to host at 0x{{.*}} (8 bytes)
- // CHECK: omptarget error: Call to getTargetPointer returned null pointer (device failure or illegal mapping).
- // CHECK: omptarget fatal error 1: failure of target construct while offloading is mandatory
