# Research: sources/llvm-project/openmp/runtime/test/affinity/redetect.c

## Purpose
Validates that a forked child process can change its initial CPU affinity mask and that libomp redetects the child's narrowed mask after a parallel region.

## Important APIs/Data Structures
- Includes/declarations: `libomp_test_affinity.h`, `omp.h`, `stdio.h`, `stdlib.h`, `sys/wait.h`, `sys/types.h`, `unistd.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_get_thread_num`.
- OpenMP directives used: `
  #pragma omp parallel`, `    #pragma omp single`, `    #pragma omp parallel`, `      #pragma omp single`.
- Local helpers, macros, or test entry points: `set_subset_affinity`, `main`, `_GNU_SOURCE`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `set_subset_affinity`, `main`. The OpenMP regions/directives that drive the behavior are `
  #pragma omp parallel`, `    #pragma omp single`, `    #pragma omp parallel`, `      #pragma omp single`. The process path forks, so parent and child exit status handling is part of the correctness check.

## Dependencies
Header dependencies visible from the source are `libomp_test_affinity.h`, `omp.h`, `stdio.h`, `stdlib.h`, `sys/wait.h`, `sys/types.h`, `unistd.h`. Lit feature requirements: // REQUIRES: linux. Important environment/configuration symbols referenced include `RUN`, `KMP_AFFINITY`, `REQUIRES`, `AFFINITY_MAX_CPUS`, `EXIT_SUCCESS`, `EXIT_FAILURE`, `WIFEXITED`, `WEXITSTATUS`.

## Integration Points
The file integrates with LLVM lit through 3 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It relies on libomp affinity/topology test helpers for masks, places, and partition checks.

## Risks
- Affinity/topology behavior depends on host CPU masks, place availability, and optional hwloc support.
- Direct libomp ABI or KMP extension usage can break when internal entry-point signatures or extension semantics change.

## Test/Build Signals
- RUN: // RUN: %libomp-compile; // RUN: %libomp-run; // RUN: env KMP_AFFINITY=none %libomp-run
- REQUIRES: // REQUIRES: linux
