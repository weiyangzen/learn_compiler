# Research: sources/llvm-project/openmp/runtime/test/tasking/hidden_helper_task/gtid.cpp

## Purpose
Hidden-helper task runtime test for `gtid`, exercising target-style task execution and helper-thread behavior under that scenario.

## Important APIs/Data Structures
- Includes `"common.h"`.
- Important local data structures/types include `struct kmp_task_t_with_privates`, `struct anon`.
- Important callable APIs/functions include `omp_task_entry`, `assert_gtid`, `omp_get_global_thread_id`, `__kmpc_global_thread_num`, `__kmpc_omp_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_taskwait`.
- Uses direct libomp internal runtime entry points: `__kmpc_global_thread_num`, `__kmpc_omp_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_taskwait`.
- Uses OpenMP runtime APIs: `omp_get_global_thread_id`, `omp_task_entry`.
- OpenMP constructs exercised include `#pragma omp parallel for`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- Explicit tasks are created with the file-specific clauses, then synchronized by barriers, taskwaits, dependencies, or taskgroups.
- Dependency clauses or dependency arrays encode ordering constraints; later tasks or taskwaits observe those edges instead of relying on sleep timing alone.
- For internal-ABI coverage, the test manually allocates libomp task objects and submits them with dependency metadata, emulating compiler code generation.
- Assertions at the end of the run validate final counters, dependency results, generated files, or replayed task counts.

## Dependencies
- Lit directive: `RUN: %libomp-cxx-compile-and-run`.
- Lit directive: `RUN: %libomp-cxx-compile && env OMP_NUM_THREADS=1 %libomp-run`.
- Lit directive: `REQUIRES: hidden-helper`.
- Header dependencies are `"common.h"`.

## Integration Points
- Integrates direct `__kmpc` runtime entry points from `common.h` with OpenMP parallel/single regions and hidden-helper runtime environment settings.
- The observable contract is encoded as `FileCheck` comments, with variables capturing dynamic IDs and addresses instead of exact values.
- Runtime integration is parameterized by environment variables `OMP_NUM_THREADS`.
- Direct `__kmpc_*` calls couple the test to libomp internal ABI and validate paths that compiler-generated OpenMP usually exercises indirectly.

## Risks
- Hidden helper behavior is runtime-configuration sensitive and depends on internal ABI details, so tests can fail if helper thread counts, affinity, or task allocation contracts change.
- Assertions fail hard and may hide earlier diagnostic output if the final state is reached through an unexpected interleaving.
- Internal structure layouts and flags are not stable public API; libomp ABI changes can require synchronized test updates.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-cxx-compile-and-run`; `RUN: %libomp-cxx-compile && env OMP_NUM_THREADS=1 %libomp-run`.
- Requires `hidden-helper`.
- FileCheck prefixes/signals present: `CHECK`.
- C/C++ `assert` statements are part of the validation signal.
