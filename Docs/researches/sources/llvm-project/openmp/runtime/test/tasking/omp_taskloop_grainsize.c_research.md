# Research: sources/llvm-project/openmp/runtime/test/tasking/omp_taskloop_grainsize.c

## Purpose
This C runtime test belongs to the OpenMP tasking runtime behavior area. It validates `taskloop grainsize` partitioning.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_testsuite`, `omp_get_thread_num`. OpenMP clauses/directive keywords exercised: `parallel`, `shared`, `taskloop`, `grainsize`. Important macros: `#define CFDMAX_SIZE 1120`.

## Control Flow
Entry/helper functions observed: `test_omp_taskloop_grainsize`, `main`. The main path creates a controlled OpenMP region, spawns tasks or taskloops with the listed clauses, then checks final counters/prints after synchronization such as `taskwait`, taskgroup exit, barriers, or implicit region joins. Key OpenMP directives encountered: `#pragma omp parallel shared(tids)`, `#pragma omp master`, `#pragma omp taskloop grainsize(grainsize)`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <omp.h>`, `#include <stdlib.h>`, `#include "omp_testsuite.h"`. Macros/configuration in the file include `#define CFDMAX_SIZE 1120`. Run-time environment variables from lit commands: `KMP_TASKLOOP_MIN_TASKS`.

## Integration Points
Integrates with libomp task scheduling, task data environment setup, and synchronization code paths. Lit execution is described by `%libomp-compile-and-run` `%libomp-compile && env KMP_TASKLOOP_MIN_TASKS=1 %libomp-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run` `%libomp-compile && env KMP_TASKLOOP_MIN_TASKS=1 %libomp-run`. Constraints: `UNSUPPORTED: gcc-4, gcc-5, icc-16` `UNSUPPORTED: gcc-6`. Runtime status/output literals include `--------------------\nTestinternal Error: List too`.
