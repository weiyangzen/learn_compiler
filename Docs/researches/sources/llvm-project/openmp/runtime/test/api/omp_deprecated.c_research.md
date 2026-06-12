# Research: sources/llvm-project/openmp/runtime/test/api/omp_deprecated.c

## Purpose
This OpenMP runtime API test verifies deprecated nested-parallelism API calls still execute without warning noise under the configured environment. The source comments also state: The test checks that KMP_WARNINGS=false suppresses library warnings

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `stdlib.h`, `omp.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: `omp_set_nested`, `omp_get_nested`.
- OpenMP directives used: none.
- Local helpers, macros, or test entry points: `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `main`. Observable behavior is also part of the control flow: printed trace lines are matched by FileCheck patterns embedded in the source comments.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `stdlib.h`, `omp.h`. Important environment/configuration symbols referenced include `RUN`, `KMP_WARNINGS`, `CHECK`, `NOT`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source.

## Risks
- OMPT and FileCheck-heavy tests are sensitive to callback ordering, return-address formatting, and platform feature gates.
- Direct libomp ABI or KMP extension usage can break when internal entry-point signatures or extension semantics change.

## Test/Build Signals
- RUN: // RUN: %libomp-compile && env KMP_WARNINGS=false %libomp-run 2>&1 | FileCheck %s
- FileCheck coverage: 2 check-related comment line(s), including `// CHECK-NOT: omp_set_nested routine deprecated`.
