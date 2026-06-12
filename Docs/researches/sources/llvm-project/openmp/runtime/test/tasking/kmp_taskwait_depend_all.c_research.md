# Research: sources/llvm-project/openmp/runtime/test/tasking/kmp_taskwait_depend_all.c

## Purpose
Task dependency test that constructs dependency edges with OpenMP clauses or direct libomp task APIs and verifies ordering, exclusivity, or successor metadata.

## Important APIs/Data Structures
- Includes `<stdio.h>`, `<omp.h>`, `<windows.h>`, `<unistd.h>`.
- Defines macros `mysleep(n)`, `DELAY`, `DEP_ALL_MEM`, `TIED`.
- Important local data structures/types include `dep`, `task_t`, `id`, `struct DEP`, `struct task`, `struct ID`.
- Important callable APIs/functions include `thunk_m`, `thunk_s`, `__kmpc_global_thread_num`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_wait_deps`, `omp_get_thread_num`, `__kmpc_omp_task_alloc`, `omp_set_num_threads`, `omp_set_dynamic`.
- Uses direct libomp internal runtime entry points: `__kmpc_global_thread_num`, `__kmpc_omp_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_wait_deps`.
- Uses OpenMP runtime APIs: `omp_get_thread_num`, `omp_set_num_threads`, `omp_set_dynamic`.
- OpenMP constructs exercised include `#pragma omp atomic capture`, `#pragma omp atomic read`, `#pragma omp atomic`, `#pragma omp parallel`, `#pragma omp single nowait`, `#pragma omp task`, `#pragma omp task depend(in: i1, i2)`, `#pragma omp task depend(in: i3)`, and more.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- A `single` or `master` region restricts task creation/control logic to one encountering thread so dependency and callback ordering remains analyzable.
- Explicit tasks are created with the file-specific clauses, then synchronized by barriers, taskwaits, dependencies, or taskgroups.
- Dependency clauses or dependency arrays encode ordering constraints; later tasks or taskwaits observe those edges instead of relying on sleep timing alone.
- For internal-ABI coverage, the test manually allocates libomp task objects and submits them with dependency metadata, emulating compiler code generation.
- A success message is printed only after the expected ordering or state checks complete.

## Dependencies
- Lit directive: `RUN: %libomp-compile-and-run`.
- Lit directive: `UNSUPPORTED: gcc`.
- Header dependencies are `<stdio.h>`, `<omp.h>`, `<windows.h>`, `<unistd.h>`.

## Integration Points
- Integrates OpenMP pragmas, libomp lit substitutions, omp_testsuite helpers, and in some files direct `__kmpc` task runtime entry points.
- Direct `__kmpc_*` calls couple the test to libomp internal ABI and validate paths that compiler-generated OpenMP usually exercises indirectly.

## Risks
- Task execution is nondeterministic by design, so correctness often depends on dependency edges, atomics, taskwait/taskgroup boundaries, and runtime-specific internal ABI behavior.
- Compiler/runtime support is explicitly constrained by `UNSUPPORTED` directives; expanding support may require revisiting expected callback or codegen behavior.
- Sleep-based timing windows can expose scheduler races if runtime progress, helper-thread availability, or host load changes substantially.
- Internal structure layouts and flags are not stable public API; libomp ABI changes can require synchronized test updates.
- OpenMP 5.x dependency features have uneven compiler support, reflected by version gates and potential portability risk.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile-and-run`.
- Unsupported configurations include `gcc`.
- Runtime success is indicated by a `pass`/`passed`/`Passed` diagnostic after validation logic succeeds.
- This test primarily relies on successful compilation/execution and process exit status rather than FileCheck output matching.
