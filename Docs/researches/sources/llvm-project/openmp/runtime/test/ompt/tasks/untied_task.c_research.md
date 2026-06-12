# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/untied_task.c

## Purpose
OMPT untied task test that checks task frame metadata, scheduling callbacks, and nested task visibility for an untied task that can resume around synchronization.

## Important APIs/Data Structures
- Includes `"callback.h"`, `<omp.h>`.
- Defines macros `TEST_NEED_PRINT_FRAME_FROM_OUTLINED_FN`.
- Important callable APIs/functions include `omp_set_nested`.
- Relies on the OMPT callback harness in `callback.h` for thread/task IDs, callback registration, frame printing, and fuzzy return-address output.
- Uses OpenMP runtime APIs: `omp_set_nested`.
- Key OMPT events checked include `ompt_event_parallel_begin`, `ompt_event_implicit_task_begin`, `ompt_event_task_create`, `ompt_event_barrier_explicit_begin`, `ompt_event_barrier_explicit_end`, `ompt_event_barrier_implicit_parallel_begin`, `ompt_event_barrier_implicit_parallel_end`, `ompt_event_implicit_task_end`, `ompt_event_task_schedule`, `ompt_event_task_end`.
- OpenMP constructs exercised include `#pragma omp parallel num_threads(2)`, `#pragma omp master`, `#pragma omp task untied shared(condition)`, `#pragma omp task if (0)`, `#pragma omp barrier`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- A `single` or `master` region restricts task creation/control logic to one encountering thread so dependency and callback ordering remains analyzable.
- Explicit tasks are created with the file-specific clauses, then synchronized by barriers, taskwaits, dependencies, or taskgroups.
- For OMPT tests, FileCheck consumes callback output and verifies begin/end pairing, task IDs, parallel IDs, return addresses, and event-specific status fields.

## Dependencies
- Lit directive: `RUN: %libomp-compile-and-run | %sort-threads | FileCheck %s`.
- Lit directive: `REQUIRES: ompt`.
- Header dependencies are `"callback.h"`, `<omp.h>`.
- Requires the OMPT callback test support header `callback.h`, including callback registration and formatted event output.

## Integration Points
- Integrates with the OMPT callback test harness through `callback.h` and FileCheck expectations that match task, taskloop, dependency, and scheduling events.
- The observable contract is encoded as `FileCheck` comments, with variables capturing dynamic IDs and addresses instead of exact values.
- The lit pipeline sorts thread-tagged output before checking, reducing nondeterminism from concurrent callback emission.

## Risks
- Ordering is inherently concurrent, so the test relies on FileCheck variables, sorted thread output where requested, and stable OMPT flag names rather than fixed thread interleavings.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile-and-run | %sort-threads | FileCheck %s`.
- Requires `ompt`.
- FileCheck prefixes/signals present: `CHECK-NOT`, `CHECK`.
- OMPT signal density: 10 distinct event names are referenced in the checks.
