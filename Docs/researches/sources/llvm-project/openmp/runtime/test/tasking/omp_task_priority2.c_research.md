# Research: sources/llvm-project/openmp/runtime/test/tasking/omp_task_priority2.c

## Purpose
This C runtime test belongs to the OpenMP tasking runtime behavior area. It validates relative task priority ordering and throttling under `OMP_MAX_TASK_PRIORITY`.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_my_sleep`, `omp_get_max_task_priority`, `omp_get_thread_num`. OpenMP clauses/directive keywords exercised: `parallel`, `priority`, `atomic`. Important macros: `#define delay(n) my_sleep(((double)n)/1000.0)`.

## Control Flow
Entry/helper functions observed: `main`. The main path creates a controlled OpenMP region, spawns tasks or taskloops with the listed clauses, then checks final counters/prints after synchronization such as `taskwait`, taskgroup exit, barriers, or implicit region joins. Key OpenMP directives encountered: `#pragma omp parallel num_threads(2)`, `#pragma omp task priority(1)`, `#pragma omp atomic capture`, `#pragma omp task priority(2)`, `#pragma omp task priority(0)`, `#pragma omp task`, `#pragma omp atomic read`, `#pragma omp atomic`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <omp.h>`, `#include "omp_my_sleep.h"`. Macros/configuration in the file include `#define delay(n) my_sleep(((double)n)/1000.0)`. Run-time environment variables from lit commands: `OMP_MAX_TASK_PRIORITY`.

## Integration Points
Integrates with libomp task scheduling, task data environment setup, and synchronization code paths. Lit execution is described by `%libomp-compile && env OMP_MAX_TASK_PRIORITY='2' %libomp-run`.

## Risks
The expected output is order-sensitive; scheduler or diagnostic noise can cause FileCheck failures even if the computation is otherwise correct. Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results. Scheduling policy and environment variables are part of the contract, so host load or runtime throttling changes can expose nondeterminism.

## Test/Build Signals
Build/run lines: `%libomp-compile && env OMP_MAX_TASK_PRIORITY='2' %libomp-run`. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared. FileCheck expectations are present; sample signals: `CHECK: parallel 1`, `CHECK-NEXT: P2`, `CHECK-NEXT: P1`, `CHECK-NEXT: P0`, `CHECK-NEXT: P0`, plus 6 more. Runtime status/output literals were not summarized because source string literals are mostly diagnostic/trace text.
