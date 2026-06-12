# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/taskloop.c

## Purpose
OMPT taskloop coverage test that verifies taskloop begin/end, generated explicit task creation, chunk reporting, and taskgroup wait events.

## Important APIs/Data Structures
- Includes `"callback.h"`, `<omp.h>`.
- Relies on the OMPT callback harness in `callback.h` for thread/task IDs, callback registration, frame printing, and fuzzy return-address output.
- Key OMPT events checked include `ompt_event_parallel_begin`, `ompt_event_implicit_task_begin`, `ompt_event_taskgroup_begin`, `ompt_event_taskloop_begin`, `ompt_event_task_create`, `ompt_event_taskloop_end`, `ompt_event_wait_taskgroup_begin`, `ompt_event_wait_taskgroup_end`, `ompt_event_taskgroup_end`, `ompt_event_implicit_task_end`, and more.
- OpenMP constructs exercised include `#pragma omp parallel num_threads(2)`, `#pragma omp barrier`, `#pragma omp master`, `#pragma omp taskloop`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- A `single` or `master` region restricts task creation/control logic to one encountering thread so dependency and callback ordering remains analyzable.
- A `taskloop` construct expands loop iterations into explicit tasks or chunks, then the surrounding taskgroup/wait boundary observes completion.
- For OMPT tests, FileCheck consumes callback output and verifies begin/end pairing, task IDs, parallel IDs, return addresses, and event-specific status fields.

## Dependencies
- Lit directive: `RUN: %libomp-compile-and-run | FileCheck %s`.
- Lit directive: `RUN: %libomp-compile-and-run | FileCheck --check-prefix=TASKS %s`.
- Lit directive: `REQUIRES: ompt`.
- Lit directive: `UNSUPPORTED: gcc-4, gcc-5, icc-16`.
- Lit directive: `UNSUPPORTED: gcc-6`.
- Header dependencies are `"callback.h"`, `<omp.h>`.
- Requires the OMPT callback test support header `callback.h`, including callback registration and formatted event output.

## Integration Points
- Integrates with the OMPT callback test harness through `callback.h` and FileCheck expectations that match task, taskloop, dependency, and scheduling events.
- The observable contract is encoded as `FileCheck` comments, with variables capturing dynamic IDs and addresses instead of exact values.

## Risks
- Ordering is inherently concurrent, so the test relies on FileCheck variables, sorted thread output where requested, and stable OMPT flag names rather than fixed thread interleavings.
- Compiler/runtime support is explicitly constrained by `UNSUPPORTED` directives; expanding support may require revisiting expected callback or codegen behavior.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile-and-run | FileCheck %s`; `RUN: %libomp-compile-and-run | FileCheck --check-prefix=TASKS %s`.
- Requires `ompt`.
- Unsupported configurations include `gcc-4, gcc-5, icc-16`; `gcc-6`.
- FileCheck prefixes/signals present: `CHECK`, `CHECK-SAME`, `CHECK-NOT`, `CHECK-DAG`, `TASKS`.
- OMPT signal density: 13 distinct event names are referenced in the checks.
