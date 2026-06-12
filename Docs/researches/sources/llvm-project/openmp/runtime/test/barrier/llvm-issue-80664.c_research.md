# Research: sources/llvm-project/openmp/runtime/test/barrier/llvm-issue-80664.c

## Purpose
This synchronization test regresses a barrier/task interaction under passive wait policy and several fork-join barrier algorithms. The source comments also state: LLVM ISSUE 80664: https://github.com/llvm/llvm-project/issues/80664 Distributed barrier + OMP_WAIT_POLICY=passive hangs in library termination Reason: the resume logic in __kmp_free_team() was faulty and, when checking for sleep status, didn't look at correct location for distributed barrier.

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `stdlib.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: none extracted by name.
- OpenMP directives used: `#pragma omp parallel`, `#pragma omp task`, `#pragma omp atomic`.
- Local helpers, macros, or test entry points: `test_omp_barrier`, `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `test_omp_barrier`, `main`. The OpenMP regions/directives that drive the behavior are `#pragma omp parallel`, `#pragma omp task`, `#pragma omp atomic`.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `stdlib.h`. Important environment/configuration symbols referenced include `RUN`, `OMP_WAIT_POLICY`, `KMP_FORKJOIN_BARRIER_PATTERN`, `LLVM`, `ISSUE`, `EXIT_SUCCESS`.

## Integration Points
The file integrates with LLVM lit through 9 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source.

## Risks
- Timing and spin-wait loops can be sensitive to scheduler latency or oversubscription.
- Environment parsing is part of the test surface, so changes in diagnostics or default ICV precedence can affect results.
- Direct libomp ABI or KMP extension usage can break when internal entry-point signatures or extension semantics change.
- Concurrency regressions may appear as rare hangs, lost updates, or nondeterministic traces rather than simple compile failures.

## Test/Build Signals
- RUN: // RUN: %libomp-compile; // RUN: env OMP_WAIT_POLICY=passive \; // RUN:     KMP_FORKJOIN_BARRIER_PATTERN='linear,linear' %libomp-run; // RUN: env OMP_WAIT_POLICY=passive \; // RUN:     KMP_FORKJOIN_BARRIER_PATTERN='tree,tree' %libomp-run; // RUN: env OMP_WAIT_POLICY=passive \; // RUN:     KMP_FORKJOIN_BARRIER_PATTERN='hyper,hyper' %libomp-run; // RUN: env OMP_WAIT_POLICY=passive \; ... plus 1 more
