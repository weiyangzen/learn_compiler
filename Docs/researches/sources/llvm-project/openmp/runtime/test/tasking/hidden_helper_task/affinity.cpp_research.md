# Research: sources/llvm-project/openmp/runtime/test/tasking/hidden_helper_task/affinity.cpp

## Purpose
Hidden-helper task runtime test for `affinity`, exercising target-style task execution and helper-thread behavior under that scenario.

## Important APIs/Data Structures
- Includes `"common.h"`.
- Important local data structures/types include `struct kmp_task_t_with_privates`, `struct anon`.
- Important callable APIs/functions include `omp_task_entry`, `__kmpc_global_thread_num`, `__kmpc_taskgroup`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task`, `__kmpc_end_taskgroup`.
- Uses direct libomp internal runtime entry points: `__kmpc_global_thread_num`, `__kmpc_taskgroup`, `__kmpc_omp_target_task_alloc`, `__kmpc_omp_task`, `__kmpc_end_taskgroup`.
- Uses OpenMP runtime APIs: `omp_task_entry`.
- OpenMP constructs exercised include `#pragma omp parallel for`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- For internal-ABI coverage, the test manually allocates libomp task objects and submits them with dependency metadata, emulating compiler code generation.
- Assertions at the end of the run validate final counters, dependency results, generated files, or replayed task counts.

## Dependencies
- Lit directive: `REQUIRES: hidden-helper`.
- Lit directive: `RUN: %libomp-cxx-compile`.
- Lit directive: `RUN: env LIBOMP_USE_HIDDEN_HELPER_TASK=1 LIBOMP_NUM_HIDDEN_HELPER_THREADS=8 \`.
- Lit directive: `RUN:     KMP_HIDDEN_HELPER_AFFINITY=verbose,granularity=socket,compact %libomp-run 2>&1 | FileCheck --check-prefix=SOCKET %s`.
- Lit directive: `RUN: env LIBOMP_USE_HIDDEN_HELPER_TASK=1 LIBOMP_NUM_HIDDEN_HELPER_THREADS=8 \`.
- Lit directive: `RUN:     KMP_HIDDEN_HELPER_AFFINITY=verbose,granularity=core,scatter %libomp-run 2>&1 | FileCheck --check-prefix=CORE %s`.
- Lit directive: `RUN: env LIBOMP_USE_HIDDEN_HELPER_TASK=1 LIBOMP_NUM_HIDDEN_HELPER_THREADS=8 \`.
- Lit directive: `RUN:     KMP_HIDDEN_HELPER_AFFINITY='verbose,granularity=fine,explicit,proclist=[0,1]' %libomp-run 2>&1 | FileCheck --check-prefix=FINE %s`.
- Lit directive: `RUN: env LIBOMP_USE_HIDDEN_HELPER_TASK=1 LIBOMP_NUM_HIDDEN_HELPER_THREADS=8 \`.
- Lit directive: `RUN:     KMP_HIDDEN_HELPER_AFFINITY=verbose,granularity=socket,compact KMP_AFFINITY=compact,granularity=fine %libomp-run 2>&1 | FileCheck --check-prefix=SOCKET %s`.
- Additional lit directives are present (10 more).
- Header dependencies are `"common.h"`.

## Integration Points
- Integrates direct `__kmpc` runtime entry points from `common.h` with OpenMP parallel/single regions and hidden-helper runtime environment settings.
- The observable contract is encoded as `FileCheck` comments, with variables capturing dynamic IDs and addresses instead of exact values.
- Runtime integration is parameterized by environment variables `LIBOMP_USE_HIDDEN_HELPER_TASK`.
- Direct `__kmpc_*` calls couple the test to libomp internal ABI and validate paths that compiler-generated OpenMP usually exercises indirectly.

## Risks
- Hidden helper behavior is runtime-configuration sensitive and depends on internal ABI details, so tests can fail if helper thread counts, affinity, or task allocation contracts change.
- Assertions fail hard and may hide earlier diagnostic output if the final state is reached through an unexpected interleaving.
- Internal structure layouts and flags are not stable public API; libomp ABI changes can require synchronized test updates.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-cxx-compile`; `RUN: env LIBOMP_USE_HIDDEN_HELPER_TASK=1 LIBOMP_NUM_HIDDEN_HELPER_THREADS=8 \`; `RUN:     KMP_HIDDEN_HELPER_AFFINITY=verbose,granularity=socket,compact %libomp-run 2>&1 | FileCheck --check-prefix=SOCKET %s`; `RUN: env LIBOMP_USE_HIDDEN_HELPER_TASK=1 LIBOMP_NUM_HIDDEN_HELPER_THREADS=8 \`; `RUN:     KMP_HIDDEN_HELPER_AFFINITY=verbose,granularity=core,scatter %libomp-run 2>&1 | FileCheck --check-prefix=CORE %s`; `RUN: env LIBOMP_USE_HIDDEN_HELPER_TASK=1 LIBOMP_NUM_HIDDEN_HELPER_THREADS=8 \`; `RUN:     KMP_HIDDEN_HELPER_AFFINITY='verbose,granularity=fine,explicit,proclist=[0,1]' %libomp-run 2>&1 | FileCheck --check-prefix=FINE %s`; `RUN: env LIBOMP_USE_HIDDEN_HELPER_TASK=1 LIBOMP_NUM_HIDDEN_HELPER_THREADS=8 \`; `RUN:     KMP_HIDDEN_HELPER_AFFINITY=verbose,granularity=socket,compact KMP_AFFINITY=compact,granularity=fine %libomp-run 2>&1 | FileCheck --check-prefix=SOCKET %s`; `RUN: env LIBOMP_USE_HIDDEN_HELPER_TASK=1 LIBOMP_NUM_HIDDEN_HELPER_THREADS=8 \`; `RUN:     KMP_HIDDEN_HELPER_AFFINITY=verbose,granularity=core,scatter KMP_AFFINITY=compact,granularity=socket %libomp-run 2>&1 | FileCheck --check-prefix=CORE %s`; `RUN: env LIBOMP_USE_HIDDEN_HELPER_TASK=1 LIBOMP_NUM_HIDDEN_HELPER_THREADS=8 \`; `RUN:     KMP_HIDDEN_HELPER_AFFINITY='verbose,granularity=fine,explicit,proclist=[0,1]' KMP_AFFINITY=compact,granularity=core %libomp-run 2>&1 | FileCheck --check-prefix=FINE %s`; `RUN: env LIBOMP_USE_HIDDEN_HELPER_TASK=1 LIBOMP_NUM_HIDDEN_HELPER_THREADS=8 \`; `RUN:     KMP_HIDDEN_HELPER_AFFINITY=verbose,granularity=socket,compact OMP_PROC_BIND=close OMP_PLACES=threads %libomp-run 2>&1 | FileCheck --check-prefix=SOCKET %s`; `RUN: env LIBOMP_USE_HIDDEN_HELPER_TASK=1 LIBOMP_NUM_HIDDEN_HELPER_THREADS=8 \`; `RUN:     KMP_HIDDEN_HELPER_AFFINITY=verbose,granularity=core,scatter OMP_PROC_BIND=close OMP_PLACES=sockets %libomp-run 2>&1 | FileCheck --check-prefix=CORE %s`; `RUN: env LIBOMP_USE_HIDDEN_HELPER_TASK=1 LIBOMP_NUM_HIDDEN_HELPER_THREADS=8 \`; `RUN:     KMP_HIDDEN_HELPER_AFFINITY='verbose,granularity=fine,explicit,proclist=[0,1]' OMP_PROC_BIND=cores OMP_PLACES=cores %libomp-run 2>&1 | FileCheck --check-prefix=FINE %s`.
- Requires `hidden-helper`.
- C/C++ `assert` statements are part of the validation signal.
