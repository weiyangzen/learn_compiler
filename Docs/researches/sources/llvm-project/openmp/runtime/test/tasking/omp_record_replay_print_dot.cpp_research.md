# Research: sources/llvm-project/openmp/runtime/test/tasking/omp_record_replay_print_dot.cpp

## Purpose
Experimental taskgraph record/replay test that records task dependencies or taskloops through libomp taskgraph entry points and verifies replayed execution.

## Important APIs/Data Structures
- Includes `<iostream>`, `<fstream>`, `<sstream>`, `<cassert>`.
- Important local data structures/types include `ident_t`, `struct ident`.
- Important callable APIs/functions include `func`, `__kmpc_global_thread_num`, `__kmpc_start_record_task`, `__kmpc_end_record_task`.
- Uses direct libomp internal runtime entry points: `__kmpc_global_thread_num`, `__kmpc_start_record_task`, `__kmpc_end_record_task`.
- OpenMP constructs exercised include `#pragma omp atomic`, `#pragma omp parallel`, `#pragma omp single`, `#pragma omp task depend(out : x)`, `#pragma omp task depend(in : x) depend(out : y)`, `#pragma omp task depend(in : y)`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- A `single` or `master` region restricts task creation/control logic to one encountering thread so dependency and callback ordering remains analyzable.
- Explicit tasks are created with the file-specific clauses, then synchronized by barriers, taskwaits, dependencies, or taskgroups.
- Dependency clauses or dependency arrays encode ordering constraints; later tasks or taskwaits observe those edges instead of relying on sleep timing alone.
- For internal-ABI coverage, the test manually allocates libomp task objects and submits them with dependency metadata, emulating compiler code generation.
- Assertions at the end of the run validate final counters, dependency results, generated files, or replayed task counts.

## Dependencies
- Lit directive: `REQUIRES: omp_taskgraph_experimental`.
- Lit directive: `RUN: %libomp-cxx-compile-and-run`.
- Header dependencies are `<iostream>`, `<fstream>`, `<sstream>`, `<cassert>`.

## Integration Points
- Integrates OpenMP pragmas, libomp lit substitutions, omp_testsuite helpers, and in some files direct `__kmpc` task runtime entry points.
- The observable contract is encoded as `FileCheck` comments, with variables capturing dynamic IDs and addresses instead of exact values.
- Direct `__kmpc_*` calls couple the test to libomp internal ABI and validate paths that compiler-generated OpenMP usually exercises indirectly.

## Risks
- Task execution is nondeterministic by design, so correctness often depends on dependency edges, atomics, taskwait/taskgroup boundaries, and runtime-specific internal ABI behavior.
- Assertions fail hard and may hide earlier diagnostic output if the final state is reached through an unexpected interleaving.
- Internal structure layouts and flags are not stable public API; libomp ABI changes can require synchronized test updates.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-cxx-compile-and-run`.
- Requires `omp_taskgraph_experimental`.
- FileCheck prefixes/signals present: `CHECK`.
- Runtime success is indicated by a `pass`/`passed`/`Passed` diagnostic after validation logic succeeds.
- C/C++ `assert` statements are part of the validation signal.
