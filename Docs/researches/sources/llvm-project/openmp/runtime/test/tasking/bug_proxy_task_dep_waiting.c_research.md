# Research: sources/llvm-project/openmp/runtime/test/tasking/bug_proxy_task_dep_waiting.c

## Purpose
Regression test for `bug_proxy_task_dep_waiting`, focused on preserving a previously fixed OpenMP runtime behavior in the listed tasking or parallel area.

## Important APIs/Data Structures
- Includes `<stdint.h>`, `<stdio.h>`, `<omp.h>`, `"omp_testsuite.h"`, `"omp_my_sleep.h"`.
- Important local data structures/types include `ident_t`, `flags`, `kmp_task_t`, `kmp_intptr_t`, `kmp_int32`, `kmp_uint8`, `bool`, `struct ident`, and more.
- Important callable APIs/functions include `kmp_int32`, `__kmpc_global_thread_num`, `__kmpc_omp_task_alloc`, `__kmpc_proxy_task_completed_ooo`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_task`, `task_entry`.
- Uses direct libomp internal runtime entry points: `__kmpc_global_thread_num`, `__kmpc_omp_task_alloc`, `__kmpc_proxy_task_completed_ooo`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_task`.
- OpenMP constructs exercised include `#pragma omp target nowait depend(out: dep)`, `#pragma omp task shared(first_task_finished) depend(inout: dep)`, `#pragma omp task shared(second_task_finished) depend(in: dep)`, `#pragma omp taskwait`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- Explicit tasks are created with the file-specific clauses, then synchronized by barriers, taskwaits, dependencies, or taskgroups.
- Dependency clauses or dependency arrays encode ordering constraints; later tasks or taskwaits observe those edges instead of relying on sleep timing alone.
- For internal-ABI coverage, the test manually allocates libomp task objects and submits them with dependency metadata, emulating compiler code generation.

## Dependencies
- Lit directive: `RUN: %libomp-compile-and-run`.
- Lit directive: `UNSUPPORTED: gcc`.
- Lit directive: `UNSUPPORTED: linux`.
- Header dependencies are `<stdint.h>`, `<stdio.h>`, `<omp.h>`, `"omp_testsuite.h"`, `"omp_my_sleep.h"`.
- Depends on the OpenMP testsuite helper macros and result conventions from `omp_testsuite.h`.
- Uses `omp_my_sleep.h` or platform sleep wrappers to create timing windows without hardwiring platform-specific calls in the test body.

## Integration Points
- Integrates OpenMP pragmas, libomp lit substitutions, omp_testsuite helpers, and in some files direct `__kmpc` task runtime entry points.
- Direct `__kmpc_*` calls couple the test to libomp internal ABI and validate paths that compiler-generated OpenMP usually exercises indirectly.

## Risks
- Task execution is nondeterministic by design, so correctness often depends on dependency edges, atomics, taskwait/taskgroup boundaries, and runtime-specific internal ABI behavior.
- Compiler/runtime support is explicitly constrained by `UNSUPPORTED` directives; expanding support may require revisiting expected callback or codegen behavior.
- Sleep-based timing windows can expose scheduler races if runtime progress, helper-thread availability, or host load changes substantially.
- Internal structure layouts and flags are not stable public API; libomp ABI changes can require synchronized test updates.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile-and-run`.
- Unsupported configurations include `gcc`; `linux`.
- This test primarily relies on successful compilation/execution and process exit status rather than FileCheck output matching.
