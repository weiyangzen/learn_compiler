# Research: sources/llvm-project/openmp/runtime/test/tasking/kmp_taskloop.c

## Purpose
Taskloop runtime test that checks taskloop partitioning, reductions, grainsize/num_tasks behavior, or OpenMP 5 taskloop semantics.

## Important APIs/Data Structures
- Includes `<stdio.h>`, `<omp.h>`, `"omp_my_sleep.h"`.
- Defines macros `N`, `GRAIN`, `STRIDE`.
- Important local data structures/types include `ident_t`, `kmp_uint64`, `kmp_int64`, `struct ident`, `struct shar`, `struct task`.
- Important callable APIs/functions include `__task_dup_entry`, `__kmpc_taskloop`, `__kmpc_omp_task_alloc`, `__kmpc_atomic_fixed4_add`, `__kmpc_global_thread_num`, `task_entry`, `omp_get_thread_num`, `omp_set_dynamic`.
- Uses direct libomp internal runtime entry points: `__kmpc_taskloop`, `__kmpc_omp_task_alloc`, `__kmpc_atomic_fixed4_add`, `__kmpc_global_thread_num`.
- Uses OpenMP runtime APIs: `omp_get_thread_num`, `omp_set_dynamic`.
- OpenMP constructs exercised include `#pragma omp parallel num_threads(N)`, `#pragma omp master`, `#pragma omp taskloop num_tasks(N) lastprivate(j)`, `#pragma omp atomic`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- A `single` or `master` region restricts task creation/control logic to one encountering thread so dependency and callback ordering remains analyzable.
- A `taskloop` construct expands loop iterations into explicit tasks or chunks, then the surrounding taskgroup/wait boundary observes completion.
- For internal-ABI coverage, the test manually allocates libomp task objects and submits them with dependency metadata, emulating compiler code generation.
- A success message is printed only after the expected ordering or state checks complete.

## Dependencies
- Lit directive: `RUN: %libomp-compile-and-run`.
- Lit directive: `RUN: %libomp-compile && env KMP_TASKLOOP_MIN_TASKS=1 %libomp-run`.
- Header dependencies are `<stdio.h>`, `<omp.h>`, `"omp_my_sleep.h"`.
- Uses `omp_my_sleep.h` or platform sleep wrappers to create timing windows without hardwiring platform-specific calls in the test body.

## Integration Points
- Integrates OpenMP pragmas, libomp lit substitutions, omp_testsuite helpers, and in some files direct `__kmpc` task runtime entry points.
- Runtime integration is parameterized by environment variables `KMP_TASKLOOP_MIN_TASKS`.
- Direct `__kmpc_*` calls couple the test to libomp internal ABI and validate paths that compiler-generated OpenMP usually exercises indirectly.

## Risks
- Task execution is nondeterministic by design, so correctness often depends on dependency edges, atomics, taskwait/taskgroup boundaries, and runtime-specific internal ABI behavior.
- Sleep-based timing windows can expose scheduler races if runtime progress, helper-thread availability, or host load changes substantially.
- Internal structure layouts and flags are not stable public API; libomp ABI changes can require synchronized test updates.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile-and-run`; `RUN: %libomp-compile && env KMP_TASKLOOP_MIN_TASKS=1 %libomp-run`.
- Runtime success is indicated by a `pass`/`passed`/`Passed` diagnostic after validation logic succeeds.
- This test primarily relies on successful compilation/execution and process exit status rather than FileCheck output matching.
