# Research: sources/llvm-project/openmp/runtime/test/tasking/kmp_detach_tasks_t3.c

## Purpose
Tasking test for detached task/event-handle semantics and the interaction between detach completion, taskwait, and nested task structure.

## Important APIs/Data Structures
- Includes `<stdio.h>`, `<omp.h>`, `"omp_my_sleep.h"`.
- Defines macros `PTASK_FLAG_DETACHABLE`.
- Important local data structures/types include `id`, `ident_t`, `ed`, `dep`, `kmp_uint64`, `kmp_int64`, `struct ID`, `struct ident`, and more.
- Important callable APIs/functions include `__kmpc_global_thread_num`, `__kmpc_omp_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_task`, `__kmpc_task_allow_completion_event`, `task_entry`, `omp_get_max_threads`, `omp_set_dynamic`, `omp_fulfill_event`, and more.
- Uses direct libomp internal runtime entry points: `__kmpc_global_thread_num`, `__kmpc_omp_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_task`, `__kmpc_task_allow_completion_event`.
- Uses OpenMP runtime APIs: `omp_get_max_threads`, `omp_set_dynamic`, `omp_fulfill_event`, `omp_get_thread_num`.
- OpenMP constructs exercised include `#pragma omp parallel //num_threads(N)`, `#pragma omp master`, `#pragma omp task depend(inout:nt)`, `#pragma omp task detach(evt)`, `#pragma omp taskwait`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- A `single` or `master` region restricts task creation/control logic to one encountering thread so dependency and callback ordering remains analyzable.
- Explicit tasks are created with the file-specific clauses, then synchronized by barriers, taskwaits, dependencies, or taskgroups.
- Dependency clauses or dependency arrays encode ordering constraints; later tasks or taskwaits observe those edges instead of relying on sleep timing alone.
- Detached tasks use an event handle and call fulfillment before the enclosing `taskwait` or taskgroup can complete.
- For internal-ABI coverage, the test manually allocates libomp task objects and submits them with dependency metadata, emulating compiler code generation.
- A success message is printed only after the expected ordering or state checks complete.

## Dependencies
- Lit directive: `RUN: %libomp-compile && env OMP_NUM_THREADS='3' %libomp-run`.
- Lit directive: `RUN: %libomp-compile && env OMP_NUM_THREADS='1' %libomp-run`.
- Lit directive: `UNSUPPORTED: gcc`.
- Header dependencies are `<stdio.h>`, `<omp.h>`, `"omp_my_sleep.h"`.
- Uses `omp_my_sleep.h` or platform sleep wrappers to create timing windows without hardwiring platform-specific calls in the test body.

## Integration Points
- Integrates OpenMP pragmas, libomp lit substitutions, omp_testsuite helpers, and in some files direct `__kmpc` task runtime entry points.
- Runtime integration is parameterized by environment variables `OMP_NUM_THREADS`.
- Direct `__kmpc_*` calls couple the test to libomp internal ABI and validate paths that compiler-generated OpenMP usually exercises indirectly.

## Risks
- Task execution is nondeterministic by design, so correctness often depends on dependency edges, atomics, taskwait/taskgroup boundaries, and runtime-specific internal ABI behavior.
- Compiler/runtime support is explicitly constrained by `UNSUPPORTED` directives; expanding support may require revisiting expected callback or codegen behavior.
- Sleep-based timing windows can expose scheduler races if runtime progress, helper-thread availability, or host load changes substantially.
- Internal structure layouts and flags are not stable public API; libomp ABI changes can require synchronized test updates.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile && env OMP_NUM_THREADS='3' %libomp-run`; `RUN: %libomp-compile && env OMP_NUM_THREADS='1' %libomp-run`.
- Unsupported configurations include `gcc`.
- Runtime success is indicated by a `pass`/`passed`/`Passed` diagnostic after validation logic succeeds.
- This test primarily relies on successful compilation/execution and process exit status rather than FileCheck output matching.
