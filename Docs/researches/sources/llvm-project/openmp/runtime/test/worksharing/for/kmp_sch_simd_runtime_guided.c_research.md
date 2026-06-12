# Research: sources/llvm-project/openmp/runtime/test/worksharing/for/kmp_sch_simd_runtime_guided.c

## Purpose
This C runtime test belongs to the OpenMP worksharing loop scheduling and collapse behavior area. It exercises libomp SIMD-aware scheduling and runtime schedule dispatch paths.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `kmp_sch_static_balanced_chunked`, `kmp_sch_guided_simd`, `kmp_sch_runtime_simd`, `omp_get_num_threads`, `omp_get_thread_num`. OpenMP clauses/directive keywords exercised: `parallel`. Important macros: `#define delay() Sleep(1);`, `#define seten(a,b,c) _putenv_s((a),(b))`, `#define delay() usleep(10);`, `#define seten(a,b,c) setenv((a),(b),(c))`, `#define UBOUND 100`, `#define SIMD_LEN 4`.

## Control Flow
Entry/helper functions observed: `__kmpc_global_thread_num`, `__kmpc_barrier`, `__kmpc_dispatch_init_4`, `__kmpc_dispatch_init_8`, `__kmpc_dispatch_next_4`, `__kmpc_dispatch_next_8`, `main`. The control path configures an OpenMP worksharing loop, records per-iteration effects or per-thread counts, and returns failure if scheduling, ordering, collapse, or data-sharing semantics differ from expectations. Key OpenMP directives encountered: `#pragma omp parallel //num_threads(num_th)`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <stdlib.h>`, `#include <omp.h>`, `#include <windows.h>`, `#include <unistd.h>`. Macros/configuration in the file include `#define delay() Sleep(1);`, `#define seten(a,b,c) _putenv_s((a),(b))`, `#define delay() usleep(10);`, `#define seten(a,b,c) setenv((a),(b),(c))`, `#define UBOUND 100`, `#define SIMD_LEN 4`. Run-time environment variables from lit commands: `OMP_SCHEDULE`.

## Integration Points
Integrates with libomp loop dispatch, scheduling, ordered/doacross, and collapse handling. Lit execution is described by `%libomp-compile` `env OMP_SCHEDULE=guided    %libomp-run` `env OMP_SCHEDULE=guided,1  %libomp-run 1` `env OMP_SCHEDULE=guided,2  %libomp-run 2` and 4 more run lines.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results. Scheduling policy and environment variables are part of the contract, so host load or runtime throttling changes can expose nondeterminism.

## Test/Build Signals
Build/run lines: `%libomp-compile` `env OMP_SCHEDULE=guided    %libomp-run` `env OMP_SCHEDULE=guided,1  %libomp-run 1` `env OMP_SCHEDULE=guided,2  %libomp-run 2` and 4 more run lines. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared. Runtime status/output literals include `Error with chunk %d, th %d, err %d\n`, `Error with ub %d, %d, ch %d, err %d\n`, `Error with bounds %d, %d, %d, err %d\n`, `Error with ub %d, %d, %d, err %d\n`, `Error with st %d, %d, ch %d, err %d\n`, `Error with iter %llu, %llu, err %d\n`; plus 6 more.
