# Research: sources/llvm-project/openmp/runtime/test/tasking/detach_nested_task.c

## Purpose
Tasking test for detached task/event-handle semantics and the interaction between detach completion, taskwait, and nested task structure.

## Important APIs/Data Structures
- Includes `<omp.h>`, `<stdio.h>`, `"omp_my_sleep.h"`.
- Important callable APIs/functions include `foo`, `omp_get_thread_num`, `omp_fulfill_event`.
- Uses OpenMP runtime APIs: `omp_get_thread_num`, `omp_fulfill_event`.
- OpenMP constructs exercised include `#pragma omp task detach(event) firstprivate(i,n) shared(ret)`, `#pragma omp task firstprivate(event,i,j,n) shared(ret) default(none) depend(out:ret)`, `#pragma omp atomic`, `#pragma omp taskwait`, `#pragma omp parallel num_threads(4)`, `#pragma omp master`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- A `single` or `master` region restricts task creation/control logic to one encountering thread so dependency and callback ordering remains analyzable.
- Explicit tasks are created with the file-specific clauses, then synchronized by barriers, taskwaits, dependencies, or taskgroups.
- Dependency clauses or dependency arrays encode ordering constraints; later tasks or taskwaits observe those edges instead of relying on sleep timing alone.
- Detached tasks use an event handle and call fulfillment before the enclosing `taskwait` or taskgroup can complete.

## Dependencies
- Lit directive: `RUN: %libomp-compile-and-run`.
- Lit directive: `UNSUPPORTED: gcc-4, gcc-5, gcc-6, gcc-7, gcc-8, gcc-9, gcc-10`.
- Lit directive: `XFAIL: gcc-11, gcc-12`.
- Lit directive: `UNSUPPORTED: clang-10, clang-9, clang-8, clang-7`.
- Lit directive: `UNSUPPORTED: icc`.
- Header dependencies are `<omp.h>`, `<stdio.h>`, `"omp_my_sleep.h"`.
- Uses `omp_my_sleep.h` or platform sleep wrappers to create timing windows without hardwiring platform-specific calls in the test body.

## Integration Points
- Integrates OpenMP pragmas, libomp lit substitutions, omp_testsuite helpers, and in some files direct `__kmpc` task runtime entry points.

## Risks
- Task execution is nondeterministic by design, so correctness often depends on dependency edges, atomics, taskwait/taskgroup boundaries, and runtime-specific internal ABI behavior.
- Compiler/runtime support is explicitly constrained by `UNSUPPORTED` directives; expanding support may require revisiting expected callback or codegen behavior.
- Known expected failures are recorded with `XFAIL`, so a pass/fail transition should be interpreted with that lit metadata in mind.
- Sleep-based timing windows can expose scheduler races if runtime progress, helper-thread availability, or host load changes substantially.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile-and-run`.
- Unsupported configurations include `gcc-4, gcc-5, gcc-6, gcc-7, gcc-8, gcc-9, gcc-10`; `clang-10, clang-9, clang-8, clang-7`; `icc`.
- Expected-failure metadata: `gcc-11, gcc-12`.
- This test primarily relies on successful compilation/execution and process exit status rather than FileCheck output matching.
