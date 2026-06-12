# Research: sources/llvm-project/openmp/runtime/test/ompt/worksharing/for/loop_dispatch.c

## Purpose
Schedule-specific OMPT for-loop wrapper for `loop_dispatch` scheduling; it defines the schedule macro and includes the matching shared base body to reuse the callback contract.

## Important APIs/Data Structures
- Includes `"callback.h"`.
- Defines macros `WORK_SIZE`.
- Important callable APIs/functions include `omp_get_num_threads`.
- Relies on the OMPT callback harness in `callback.h` for thread/task IDs, callback registration, frame printing, and fuzzy return-address output.
- Uses OpenMP runtime APIs: `omp_get_num_threads`.
- Key OMPT events checked include `ompt_event_parallel_begin`, `ompt_event_implicit_task_begin`, `ompt_event_loop_static_begin`, `ompt_event_ws_loop_chunk_begin`, `ompt_event_loop_dynamic_begin`, `ompt_event_loop_guided_begin`.
- OpenMP constructs exercised include `#pragma omp parallel num_threads(4)`, `#pragma omp for schedule(static, WORK_SIZE / 4)`, `#pragma omp for schedule(dynamic)`, `#pragma omp for schedule(guided)`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- For OMPT tests, FileCheck consumes callback output and verifies begin/end pairing, task IDs, parallel IDs, return addresses, and event-specific status fields.

## Dependencies
- Lit directive: `RUN: %libomp-compile-and-run | %sort-threads | FileCheck %s`.
- Lit directive: `REQUIRES: ompt`.
- Lit directive: `XFAIL: gcc`.
- Header dependencies are `"callback.h"`.
- Requires the OMPT callback test support header `callback.h`, including callback registration and formatted event output.

## Integration Points
- Integrates with `callback.h` and schedule-specific wrapper files that define `SCHEDULE` before including shared base headers.
- The observable contract is encoded as `FileCheck` comments, with variables capturing dynamic IDs and addresses instead of exact values.
- The lit pipeline sorts thread-tagged output before checking, reducing nondeterminism from concurrent callback emission.

## Risks
- Loop scheduling and return-address reporting can differ by compiler and optimization, so tests use symbolic schedule output and fuzzy address checks where needed.
- Known expected failures are recorded with `XFAIL`, so a pass/fail transition should be interpreted with that lit metadata in mind.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile-and-run | %sort-threads | FileCheck %s`.
- Requires `ompt`.
- Expected-failure metadata: `gcc`.
- FileCheck prefixes/signals present: `CHECK-NOT`, `CHECK`, `CHECK-SAME`.
- OMPT signal density: 6 distinct event names are referenced in the checks.
