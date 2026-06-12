# Research: sources/llvm-project/openmp/runtime/test/ompt/tasks/taskyield.c

## Purpose
OMPT task scheduling test that forces a yielded task and verifies `ompt_task_yield`, switch, and completion scheduling statuses.

## Important APIs/Data Structures
- Includes `"callback.h"`, `<omp.h>`, `<unistd.h>`.
- Relies on the OMPT callback harness in `callback.h` for thread/task IDs, callback registration, frame printing, and fuzzy return-address output.
- Key OMPT events checked include `ompt_event_implicit_task_begin`, `ompt_event_task_create`, `ompt_event_task_schedule`.
- OpenMP constructs exercised include `#pragma omp parallel num_threads(2)`, `#pragma omp master`, `#pragma omp task shared(condition)`, `#pragma omp task shared(x)`, `#pragma omp taskyield`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- A `single` or `master` region restricts task creation/control logic to one encountering thread so dependency and callback ordering remains analyzable.
- Explicit tasks are created with the file-specific clauses, then synchronized by barriers, taskwaits, dependencies, or taskgroups.
- For OMPT tests, FileCheck consumes callback output and verifies begin/end pairing, task IDs, parallel IDs, return addresses, and event-specific status fields.

## Dependencies
- Lit directive: `RUN: %libomp-compile-and-run | %sort-threads | FileCheck %s`.
- Lit directive: `REQUIRES: ompt`.
- Lit directive: `XFAIL: gcc`.
- Header dependencies are `"callback.h"`, `<omp.h>`, `<unistd.h>`.
- Requires the OMPT callback test support header `callback.h`, including callback registration and formatted event output.

## Integration Points
- Integrates with the OMPT callback test harness through `callback.h` and FileCheck expectations that match task, taskloop, dependency, and scheduling events.
- The observable contract is encoded as `FileCheck` comments, with variables capturing dynamic IDs and addresses instead of exact values.
- The lit pipeline sorts thread-tagged output before checking, reducing nondeterminism from concurrent callback emission.

## Risks
- Ordering is inherently concurrent, so the test relies on FileCheck variables, sorted thread output where requested, and stable OMPT flag names rather than fixed thread interleavings.
- Known expected failures are recorded with `XFAIL`, so a pass/fail transition should be interpreted with that lit metadata in mind.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile-and-run | %sort-threads | FileCheck %s`.
- Requires `ompt`.
- Expected-failure metadata: `gcc`.
- FileCheck prefixes/signals present: `CHECK-NOT`, `CHECK`.
- OMPT signal density: 3 distinct event names are referenced in the checks.
