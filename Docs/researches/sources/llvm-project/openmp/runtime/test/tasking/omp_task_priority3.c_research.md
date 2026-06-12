# Research: sources/llvm-project/openmp/runtime/test/tasking/omp_task_priority3.c

## Purpose
This C runtime test belongs to the OpenMP tasking runtime behavior area. It validates priority normalization and max-priority behavior under `OMP_MAX_TASK_PRIORITY`.

## Important APIs/Data Structures
OpenMP/libomp API calls observed: `omp_get_max_task_priority`. OpenMP clauses/directive keywords exercised: `parallel`, `priority`, `atomic`.

## Control Flow
Entry/helper functions observed: `main`. The main path creates a controlled OpenMP region, spawns tasks or taskloops with the listed clauses, then checks final counters/prints after synchronization such as `taskwait`, taskgroup exit, barriers, or implicit region joins. Key OpenMP directives encountered: `#pragma omp parallel`, `#pragma omp task priority(42)`, `#pragma omp atomic`.

## Dependencies
Includes: `#include <stdio.h>`, `#include <stdlib.h>`, `#include <omp.h>`. Run-time environment variables from lit commands: `OMP_MAX_TASK_PRIORITY`.

## Integration Points
Integrates with libomp task scheduling, task data environment setup, and synchronization code paths. Lit execution is described by `%libomp-compile && env OMP_MAX_TASK_PRIORITY=42 %libomp-run`.

## Risks
Because this is concurrent OpenMP code, races in counters, missing barriers, or implementation-dependent scheduling can produce flaky results. Scheduling policy and environment variables are part of the contract, so host load or runtime throttling changes can expose nondeterminism.

## Test/Build Signals
Build/run lines: `%libomp-compile && env OMP_MAX_TASK_PRIORITY=42 %libomp-run`. Constraints: No explicit `REQUIRES`, `UNSUPPORTED`, or `XFAIL` constraints are declared. Runtime status/output literals include `error: omp_get_max_task_priority() returned %d instead of 42\n`.
