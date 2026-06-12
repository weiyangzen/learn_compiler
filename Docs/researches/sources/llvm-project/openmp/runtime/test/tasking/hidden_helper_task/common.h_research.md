# Research: sources/llvm-project/openmp/runtime/test/tasking/hidden_helper_task/common.h

## Purpose
Shared hidden-helper task ABI header that declares libomp task allocation, target-task allocation, dependency, taskwait, and taskgroup entry points used by hidden-helper task tests.

## Important APIs/Data Structures
- Includes `<cassert>`, `<cstdint>`, `<iostream>`, `<string>`.
- Important local data structures/types include `flags`, `kmp_task_t`, `struct ident_t`, `struct kmp_depend_info`, `struct kmp_task`.
- Important callable APIs/functions include `__kmpc_global_thread_num`, `__kmpc_omp_taskwait`, `__kmpc_omp_task`, `__kmpc_omp_task_with_deps`, `__kmpc_taskgroup`, `__kmpc_end_taskgroup`, `get_num_hidden_helper_threads`, `__kmpc_omp_task_alloc`, `__kmpc_omp_target_task_alloc`.
- Uses direct libomp internal runtime entry points: `__kmpc_global_thread_num`, `__kmpc_omp_task_alloc`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_taskwait`, `__kmpc_omp_task`, `__kmpc_omp_task_with_deps`, `__kmpc_taskgroup`, `__kmpc_end_taskgroup`.

## Control Flow
- For internal-ABI coverage, the test manually allocates libomp task objects and submits them with dependency metadata, emulating compiler code generation.

## Dependencies
- Header dependencies are `<cassert>`, `<cstdint>`, `<iostream>`, `<string>`.
- Acts as a dependency for sibling hidden-helper task tests rather than a standalone lit test.

## Integration Points
- Integrates direct `__kmpc` runtime entry points from `common.h` with OpenMP parallel/single regions and hidden-helper runtime environment settings.
- Runtime integration is parameterized by environment variables `LIBOMP_NUM_HIDDEN_HELPER_THREADS`.
- Direct `__kmpc_*` calls couple the test to libomp internal ABI and validate paths that compiler-generated OpenMP usually exercises indirectly.

## Risks
- Hidden helper behavior is runtime-configuration sensitive and depends on internal ABI details, so tests can fail if helper thread counts, affinity, or task allocation contracts change.
- Internal structure layouts and flags are not stable public API; libomp ABI changes can require synchronized test updates.

## Test/Build Signals
- This test primarily relies on successful compilation/execution and process exit status rather than FileCheck output matching.
