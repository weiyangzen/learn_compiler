# Research: sources/llvm-project/openmp/runtime/test/tasking/omp_task_firstprivate.c

## Purpose
This C runtime test belongs to the OpenMP tasking runtime behavior area. It validates explicit task `firstprivate` data capture.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_testsuite`. OpenMP clauses/directive keywords exercised: `parallel`, `firstprivate`.

## Control Flow
Entry/helper functions observed: `test_omp_task_firstprivate`, `main`. The main path creates a controlled OpenMP region, spawns tasks or taskloops with the listed clauses, then checks final counters/prints after synchronization such as `taskwait`, taskgroup exit, barriers, or implicit region joins. Key OpenMP directives encountered: `#pragma omp parallel`, `#pragma omp single`, `#pragma omp task firstprivate(sum)`, `#pragma omp flush`, `#pragma omp critical`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <math.h>`, `#include "omp_testsuite.h"`.

## Integration Points
Integrates with libomp task scheduling, task data environment setup, and synchronization code paths. Lit execution is described by `%libomp-compile-and-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results.

## Test/Build Signals
Build/run lines: `%libomp-compile-and-run`. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared.
