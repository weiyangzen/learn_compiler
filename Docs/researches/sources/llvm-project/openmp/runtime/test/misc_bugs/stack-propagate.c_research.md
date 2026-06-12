# Research: sources/llvm-project/openmp/runtime/test/misc_bugs/stack-propagate.c

## Purpose
This regression test checks that stack values propagate correctly through a parallel reduction. The source comments also state: https://bugs.llvm.org/show_bug.cgi?id=26540 requested stack size to be propagated from master to workers. Library implements propagation of not too big stack for Linux x86_64 platform (skipped Windows for now).

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `omp.h`, `sys/resource.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_get_thread_num`.
- OpenMP directives used: `#pragma omp parallel reduction(+:val)`.
- Local helpers, macros, or test entry points: `foo`, `main`, `STK`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `foo`, `main`. The OpenMP regions/directives that drive the behavior are `#pragma omp parallel reduction(+:val)`.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `omp.h`, `sys/resource.h`. Important environment/configuration symbols referenced include `RUN`, `STK`, `RLIMIT_STACK`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source.

## Risks
- The main risk is drift between OpenMP specification expectations, compiler support, and the libomp lit harness substitutions.

## Test/Build Signals
- RUN: // RUN: %libomp-compile-and-run
