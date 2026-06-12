# Research: sources/llvm-project/openmp/runtime/test/ompt/teams/parallel_team.c

## Purpose
OMPT teams test for `parallel_team` behavior, validating callback reporting for teams/distribute/parallel-team constructs and their implicit task context.

## Important APIs/Data Structures
- Includes `"callback.h"`.
- Relies on the OMPT callback harness in `callback.h` for thread/task IDs, callback registration, frame printing, and fuzzy return-address output.
- Key OMPT events checked include `ompt_event_initial_task_begin`, `ompt_event_teams_begin`, `ompt_event_parallel_begin`, `ompt_event_implicit_task_begin`, `ompt_event_implicit_task_end`, `ompt_event_parallel_end`, `ompt_event_initial_task_end`, `ompt_event_teams_end`.
- OpenMP constructs exercised include `#pragma omp target teams num_teams(1) thread_limit(2)`, `#pragma omp parallel num_threads(2)`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- For OMPT tests, FileCheck consumes callback output and verifies begin/end pairing, task IDs, parallel IDs, return addresses, and event-specific status fields.

## Dependencies
- Lit directive: `RUN: %libomp-compile-and-run | %sort-threads | FileCheck %s`.
- Lit directive: `REQUIRES: ompt, multicpu`.
- Lit directive: `UNSUPPORTED: gcc`.
- Lit directive: `XFAIL: icc`.
- Header dependencies are `"callback.h"`.
- Requires the OMPT callback test support header `callback.h`, including callback registration and formatted event output.

## Integration Points
- Integrates with `callback.h`, libomp lit substitutions, and FileCheck checks for teams, parallel, implicit-task, and work/distribute events.
- The observable contract is encoded as `FileCheck` comments, with variables capturing dynamic IDs and addresses instead of exact values.
- The lit pipeline sorts thread-tagged output before checking, reducing nondeterminism from concurrent callback emission.

## Risks
- Teams constructs can vary by compiler lowering and target support, so check patterns focus on callback shape and IDs while avoiding fixed device scheduling assumptions.
- Compiler/runtime support is explicitly constrained by `UNSUPPORTED` directives; expanding support may require revisiting expected callback or codegen behavior.
- Known expected failures are recorded with `XFAIL`, so a pass/fail transition should be interpreted with that lit metadata in mind.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile-and-run | %sort-threads | FileCheck %s`.
- Requires `ompt, multicpu`.
- Unsupported configurations include `gcc`.
- Expected-failure metadata: `icc`.
- FileCheck prefixes/signals present: `CHECK`, `CHECK-NOT`, `CHECK-SAME`.
- OMPT signal density: 8 distinct event names are referenced in the checks.
