# Research: sources/llvm-project/openmp/runtime/test/tasking/hidden_helper_task/single_helper_thread.c

## Purpose
Hidden-helper task runtime test for `single_helper_thread`, exercising target-style task execution and helper-thread behavior under that scenario.

## Important APIs/Data Structures
- Includes `<stdio.h>`, `<omp.h>`.
- OpenMP constructs exercised include `#pragma omp target nowait`, `#pragma omp taskwait`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A success message is printed only after the expected ordering or state checks complete.

## Dependencies
- Lit directive: `RUN: %libomp-compile && env LIBOMP_NUM_HIDDEN_HELPER_THREADS=1 %libomp-run`.
- Lit directive: `UNSUPPORTED: icc, gcc`.
- Header dependencies are `<stdio.h>`, `<omp.h>`.

## Integration Points
- Integrates direct `__kmpc` runtime entry points from `common.h` with OpenMP parallel/single regions and hidden-helper runtime environment settings.
- Runtime integration is parameterized by environment variables `LIBOMP_NUM_HIDDEN_HELPER_THREADS`.

## Risks
- Hidden helper behavior is runtime-configuration sensitive and depends on internal ABI details, so tests can fail if helper thread counts, affinity, or task allocation contracts change.
- Compiler/runtime support is explicitly constrained by `UNSUPPORTED` directives; expanding support may require revisiting expected callback or codegen behavior.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile && env LIBOMP_NUM_HIDDEN_HELPER_THREADS=1 %libomp-run`.
- Unsupported configurations include `icc, gcc`.
- Runtime success is indicated by a `pass`/`passed`/`Passed` diagnostic after validation logic succeeds.
- This test primarily relies on successful compilation/execution and process exit status rather than FileCheck output matching.
