# Research: sources/llvm-project/openmp/runtime/test/tasking/bug_taskwait_detach.cpp

## Purpose
Regression test for `bug_taskwait_detach`, focused on preserving a previously fixed OpenMP runtime behavior in the listed tasking or parallel area.

## Important APIs/Data Structures
- Includes `<omp.h>`, `<chrono>`, `<cstdint>`, `<iostream>`, `<thread>`.
- Defines macros `PTASK_FLAG_DETACHABLE`.
- Important local data structures/types include `id`, `ident_t`, `ed`, `struct ID`, `struct ident`, `struct shar`, `struct task`.
- Important callable APIs/functions include `__kmpc_global_thread_num`, `__kmpc_omp_task`, `__kmpc_task_allow_completion_event`, `target`, `task_entry`, `__kmpc_omp_task_alloc`, `omp_fulfill_event`.
- Uses direct libomp internal runtime entry points: `__kmpc_global_thread_num`, `__kmpc_omp_task_alloc`, `__kmpc_omp_task`, `__kmpc_task_allow_completion_event`.
- Uses OpenMP runtime APIs: `omp_fulfill_event`.
- OpenMP constructs exercised include `#pragma omp task detach(evt)`, `#pragma omp taskwait`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- Explicit tasks are created with the file-specific clauses, then synchronized by barriers, taskwaits, dependencies, or taskgroups.
- Detached tasks use an event handle and call fulfillment before the enclosing `taskwait` or taskgroup can complete.
- For internal-ABI coverage, the test manually allocates libomp task objects and submits them with dependency metadata, emulating compiler code generation.

## Dependencies
- Lit directive: `RUN: %libomp-cxx-compile-and-run`.
- Header dependencies are `<omp.h>`, `<chrono>`, `<cstdint>`, `<iostream>`, `<thread>`.

## Integration Points
- Integrates OpenMP pragmas, libomp lit substitutions, omp_testsuite helpers, and in some files direct `__kmpc` task runtime entry points.
- The observable contract is encoded as `FileCheck` comments, with variables capturing dynamic IDs and addresses instead of exact values.
- Direct `__kmpc_*` calls couple the test to libomp internal ABI and validate paths that compiler-generated OpenMP usually exercises indirectly.

## Risks
- Task execution is nondeterministic by design, so correctness often depends on dependency edges, atomics, taskwait/taskgroup boundaries, and runtime-specific internal ABI behavior.
- Sleep-based timing windows can expose scheduler races if runtime progress, helper-thread availability, or host load changes substantially.
- Internal structure layouts and flags are not stable public API; libomp ABI changes can require synchronized test updates.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-cxx-compile-and-run`.
- FileCheck prefixes/signals present: `CHECK`.
