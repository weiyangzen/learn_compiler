# Research: sources/llvm-project/offload/test/mapping/auto_zero_copy.cpp

## Purpose
Checks automatic zero-copy mapping behavior for eligible C++ data.

## Important APIs/Data Structures
- OpenMP directives include: `#pragma omp target teams distribute parallel for map(tofrom : a[ : n])         \`.
- Local functions/classes of interest: `main`.
- Included headers/inputs: `<cstdio>`.

## Control Flow
lit compiles and/or runs the file using its `RUN:` directives, then FileCheck or exit status validates behavior. Execution enters OpenMP target code, maps data or pointers, performs device-side work, and returns results to host checks. Printed diagnostics or `PASS` lines provide FileCheck-visible signals.

## Dependencies
- Direct source dependencies are the included headers or input files listed above.
- Depends on lit substitutions from the offload test configuration.
- Feature requirements, exclusions, or expected failures in comments determine where it runs.

## Integration Points
- Part of target data mapping coverage.
- Relies on `lit.cfg` and generated site configuration for target triples, features, runtime library paths, and FileCheck substitutions.

## Risks
- Feature requirements can skip coverage on systems without the advertised capability.
- Memory behavior depends on allocator kind, pointer association state, and host fallback semantics.

## Test/Build Signals
- // RUN: %libomptarget-compilexx-generic
- // RUN: env OMPX_APU_MAPS=1 HSA_XNACK=1 LIBOMPTARGET_INFO=30 %libomptarget-run-generic 2>&1 \
- // RUN: | %fcheck-generic -check-prefix=INFO_ZERO -check-prefix=CHECK
- // RUN: %libomptarget-compilexx-generic
- // RUN: env HSA_XNACK=0 LIBOMPTARGET_INFO=30 %libomptarget-run-generic 2>&1 \
- // RUN: | %fcheck-generic -check-prefix=INFO_COPY -check-prefix=CHECK
- // REQUIRES: amdgpu
- // REQUIRES: unified_shared_memory
- // RUN: | %fcheck-generic -check-prefix=INFO_ZERO -check-prefix=CHECK
- // RUN: | %fcheck-generic -check-prefix=INFO_COPY -check-prefix=CHECK
- // CHECK: PASS
