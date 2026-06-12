# Research: sources/llvm-project/openmp/runtime/test/tasking/omp_task_depend_resize_hashmap.c

## Purpose
Task dependency test that constructs dependency edges with OpenMP clauses or direct libomp task APIs and verifies ordering, exclusivity, or successor metadata.

## Important APIs/Data Structures
- Defines macros `NUM_DEPS`.
- OpenMP constructs exercised include `#pragma omp parallel`, `#pragma omp master`, `#pragma omp task firstprivate(i) depend(inout: deps[i])`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- A `single` or `master` region restricts task creation/control logic to one encountering thread so dependency and callback ordering remains analyzable.
- Explicit tasks are created with the file-specific clauses, then synchronized by barriers, taskwaits, dependencies, or taskgroups.
- Dependency clauses or dependency arrays encode ordering constraints; later tasks or taskwaits observe those edges instead of relying on sleep timing alone.

## Dependencies
- Lit directive: `RUN: %libomp-compile && env KMP_ENABLE_TASK_THROTTLING=0 %libomp-run`.
- Lit directive: `UNSUPPORTED: netbsd`.
- Lit directive: `UNSUPPORTED: linux`.

## Integration Points
- Integrates OpenMP pragmas, libomp lit substitutions, omp_testsuite helpers, and in some files direct `__kmpc` task runtime entry points.
- Runtime integration is parameterized by environment variables `KMP_ENABLE_TASK_THROTTLING`.

## Risks
- Task execution is nondeterministic by design, so correctness often depends on dependency edges, atomics, taskwait/taskgroup boundaries, and runtime-specific internal ABI behavior.
- Compiler/runtime support is explicitly constrained by `UNSUPPORTED` directives; expanding support may require revisiting expected callback or codegen behavior.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile && env KMP_ENABLE_TASK_THROTTLING=0 %libomp-run`.
- Unsupported configurations include `netbsd`; `linux`.
- This test primarily relies on successful compilation/execution and process exit status rather than FileCheck output matching.
