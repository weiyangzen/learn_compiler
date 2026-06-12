# Research: sources/llvm-project/openmp/runtime/test/tasking/hidden_helper_task/capacity_mix_threads.cpp

## Purpose
Hidden-helper task runtime test for `capacity_mix_threads`, exercising target-style task execution and helper-thread behavior under that scenario.

## Important APIs/Data Structures
- Includes `<omp.h>`, `<algorithm>`, `<cassert>`, `<chrono>`, `<thread>`, `<vector>`.
- Defines macros `MAX_THREADS`.
- Important callable APIs/functions include `dummy_root`, `omp_get_max_threads`, `omp_get_num_procs`.
- Uses OpenMP runtime APIs: `omp_get_max_threads`, `omp_get_num_procs`.
- OpenMP constructs exercised include `#pragma omp parallel for num_threads(N)`, `#pragma omp parallel for num_threads(N + 1)`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- Assertions at the end of the run validate final counters, dependency results, generated files, or replayed task counts.

## Dependencies
- Lit directive: `RUN: %libomp-cxx-compile-and-run`.
- Header dependencies are `<omp.h>`, `<algorithm>`, `<cassert>`, `<chrono>`, `<thread>`, `<vector>`.

## Integration Points
- Integrates direct `__kmpc` runtime entry points from `common.h` with OpenMP parallel/single regions and hidden-helper runtime environment settings.

## Risks
- Hidden helper behavior is runtime-configuration sensitive and depends on internal ABI details, so tests can fail if helper thread counts, affinity, or task allocation contracts change.
- Sleep-based timing windows can expose scheduler races if runtime progress, helper-thread availability, or host load changes substantially.
- Assertions fail hard and may hide earlier diagnostic output if the final state is reached through an unexpected interleaving.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-cxx-compile-and-run`.
- C/C++ `assert` statements are part of the validation signal.
- This test primarily relies on successful compilation/execution and process exit status rather than FileCheck output matching.
