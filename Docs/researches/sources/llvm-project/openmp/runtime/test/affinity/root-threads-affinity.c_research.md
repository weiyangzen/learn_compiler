# Research: sources/llvm-project/openmp/runtime/test/affinity/root-threads-affinity.c

## Purpose
Exercises affinity initialization for several pthread root threads that register with libomp before only one root thread enters a parallel region.

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `stdlib.h`, `omp.h`, `pthread.h`, `unistd.h`, `assert.h`, `sys/types.h`, `sys/syscall.h`, `libomp_test_affinity.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_set_num_threads`, `__kmpc_global_thread_num`, `omp_get_place_num`, `omp_get_place_num_procs`, `omp_get_place_proc_ids`, `omp_get_num_threads`, `omp_get_thread_num`.
- OpenMP directives used: `    #pragma omp atomic`, `    #pragma omp parallel`, `      #pragma omp single`, `      #pragma omp critical`.
- Local helpers, macros, or test entry points: `__kmpc_global_thread_num`, `get_os_thread_id`, `place_and_affinity_match`, `main`, `_GNU_SOURCE`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `__kmpc_global_thread_num`, `get_os_thread_id`, `place_and_affinity_match`, `main`. The OpenMP regions/directives that drive the behavior are `    #pragma omp atomic`, `    #pragma omp parallel`, `      #pragma omp single`, `      #pragma omp critical`. The test additionally creates pthread roots before or around OpenMP entry, so ordering is coordinated by shared flags and joins.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `stdlib.h`, `omp.h`, `pthread.h`, `unistd.h`, `assert.h`, `sys/types.h`, `sys/syscall.h`, `libomp_test_affinity.h`. Lit feature requirements: // REQUIRES: linux. Important environment/configuration symbols referenced include `RUN`, `LIBOMP_NUM_HIDDEN_HELPER_THREADS`, `OMP_PROC_BIND`, `OMP_PLACES`, `KMP_AFFINITY`, `REQUIRES`, `AFFINITY_MAX_CPUS`, `NULL`, `EXIT_FAILURE`, `EXIT_SUCCESS`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source. It relies on libomp affinity/topology test helpers for masks, places, and partition checks.

## Risks
- Timing and spin-wait loops can be sensitive to scheduler latency or oversubscription.
- Affinity/topology behavior depends on host CPU masks, place availability, and optional hwloc support.
- Direct libomp ABI or KMP extension usage can break when internal entry-point signatures or extension semantics change.
- Concurrency regressions may appear as rare hangs, lost updates, or nondeterministic traces rather than simple compile failures.

## Test/Build Signals
- RUN: // RUN: %libomp-compile && env LIBOMP_NUM_HIDDEN_HELPER_THREADS=0 OMP_PROC_BIND=close OMP_PLACES=cores KMP_AFFINITY=verbose %libomp-run 8 1 4
- REQUIRES: // REQUIRES: linux
