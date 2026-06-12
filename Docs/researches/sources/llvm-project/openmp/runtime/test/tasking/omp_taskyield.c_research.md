# Research: sources/llvm-project/openmp/runtime/test/tasking/omp_taskyield.c

## Purpose
This C runtime test belongs to the OpenMP tasking runtime behavior area. It validates `taskyield` interaction with a runnable task queue.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_testsuite`, `omp_my_sleep`, `omp_get_thread_num`, `omp_get_max_threads`, `omp_set_num_threads`. OpenMP clauses/directive keywords exercised: `parallel`, `taskyield`.

## Control Flow
Entry/helper functions observed: `test_omp_taskyield`, `main`. The main path creates a controlled OpenMP region, spawns tasks or taskloops with the listed clauses, then checks final counters/prints after synchronization such as `taskwait`, taskgroup exit, barriers, or implicit region joins. Key OpenMP directives encountered: `#pragma omp parallel`, `#pragma omp single`, `#pragma omp task untied`, `#pragma omp taskyield`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <math.h>`, `#include "omp_testsuite.h"`, `#include "omp_my_sleep.h"`.

## Integration Points
Integrates with libomp task scheduling, task data environment setup, and synchronization code paths. Lit execution is described by `%libomp-compile-and-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results. Scheduling policy and environment variables are part of the contract, so host load or runtime throttling changes can expose nondeterminism.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run`. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared.
