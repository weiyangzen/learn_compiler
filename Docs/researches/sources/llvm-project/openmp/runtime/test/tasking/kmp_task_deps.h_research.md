# Research: sources/llvm-project/openmp/runtime/test/tasking/kmp_task_deps.h

## Purpose
Internal ABI helper header that models compiler-generated task dependency structures so dependency-focused tasking tests can call libomp `__kmpc_*` entry points directly.

## Important APIs/Data Structures
- Includes `<stddef.h>`.
- Defines macros `KMP_TASK_DEPS_H`, `TIED`.
- Important local data structures/types include `dep`, `kmp_task_t`, `id`, `kmp_base_depnode_t`, `kmp_depnode_list_t`, `struct DEP`, `struct task`, `struct ID`, and more.
- Important callable APIs/functions include `__kmpc_omp_task_with_deps`, `__kmpc_global_thread_num`, `__kmpc_omp_task_alloc`, `__kmpc_task_get_successors`, `__kmpc_task_get_depnode`.
- Uses direct libomp internal runtime entry points: `__kmpc_omp_task_alloc`, `__kmpc_omp_task_with_deps`, `__kmpc_task_get_successors`, `__kmpc_task_get_depnode`, `__kmpc_global_thread_num`.

## Control Flow
- For internal-ABI coverage, the test manually allocates libomp task objects and submits them with dependency metadata, emulating compiler code generation.

## Dependencies
- Header dependencies are `<stddef.h>`.
- Acts as a dependency for direct dependency-graph tests that need internal task structures and successor accessors.

## Integration Points
- Integrates OpenMP pragmas, libomp lit substitutions, omp_testsuite helpers, and in some files direct `__kmpc` task runtime entry points.
- Direct `__kmpc_*` calls couple the test to libomp internal ABI and validate paths that compiler-generated OpenMP usually exercises indirectly.

## Risks
- Task execution is nondeterministic by design, so correctness often depends on dependency edges, atomics, taskwait/taskgroup boundaries, and runtime-specific internal ABI behavior.
- Internal structure layouts and flags are not stable public API; libomp ABI changes can require synchronized test updates.

## Test/Build Signals
- This test primarily relies on successful compilation/execution and process exit status rather than FileCheck output matching.
