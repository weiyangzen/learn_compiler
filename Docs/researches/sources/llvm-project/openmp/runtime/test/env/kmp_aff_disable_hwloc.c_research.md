# Research: sources/llvm-project/openmp/runtime/test/env/kmp_aff_disable_hwloc.c

## Purpose
This environment test checks that disabling KMP affinity remains compatible with hwloc topology discovery. The source comments also state: Test will assert() without fix

## Important APIs/Data Structures
- Includes/declarations: `stdio.h`, `stdlib.h`.
- OpenMP/libomp/OMPT APIs and entry points visible in the source: none extracted by name.
- OpenMP directives used: `  #pragma omp parallel`.
- Local helpers, macros, or test entry points: `test_affinity_disabled_plus_hwloc`, `main`.

## Control Flow
Execution starts in `main`, sets any requested runtime state, enters the relevant OpenMP constructs, and returns success only after explicit result checks pass. The visible local call graph is centered on `test_affinity_disabled_plus_hwloc`, `main`. The OpenMP regions/directives that drive the behavior are `  #pragma omp parallel`.

## Dependencies
Header dependencies visible from the source are `stdio.h`, `stdlib.h`. Lit feature requirements: // REQUIRES: hwloc. Important environment/configuration symbols referenced include `RUN`, `KMP_AFFINITY`, `KMP_TOPOLOGY_METHOD`, `REQUIRES`.

## Integration Points
The file integrates with LLVM lit through 1 `RUN:` directive(s), primarily using `%libomp-compile`, `%libomp-run`, `%libomp-compile-and-run`, FileCheck, or environment-prefixed executions as shown in the source.

## Risks
- Affinity/topology behavior depends on host CPU masks, place availability, and optional hwloc support.
- Direct libomp ABI or KMP extension usage can break when internal entry-point signatures or extension semantics change.

## Test/Build Signals
- RUN: // RUN: %libomp-compile && env KMP_AFFINITY=disabled KMP_TOPOLOGY_METHOD=hwloc %libomp-run
- REQUIRES: // REQUIRES: hwloc
