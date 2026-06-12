# Research: sources/llvm-project/openmp/runtime/test/ompt/worksharing/for/base_split.h

## Purpose
Shared OMPT for-loop test body for split `parallel` plus `for nowait` scheduling cases; wrapper files define `SCHEDULE` and include this header to validate work callback return addresses separately from parallel-region return addresses.

## Important APIs/Data Structures
- Includes `"callback.h"`, `<omp.h>`, `<stdio.h>`.
- Defines macros `STRINGIFY(x)`, `STR(x)`, `SCHED_OUTPUT`.
- Relies on the OMPT callback harness in `callback.h` for thread/task IDs, callback registration, frame printing, and fuzzy return-address output.
- Key OMPT events checked include `ompt_event_parallel_begin`, `ompt_event_loop_`, `ompt_event_parallel_end`, `ompt_event_runtime_shutdown`.
- OpenMP constructs exercised include `#pragma omp parallel num_threads(4)`, `#pragma omp for schedule(SCHEDULE) nowait`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- A parallel region or combined parallel worksharing region creates the team whose implicit tasks drive the tested behavior.
- For OMPT tests, FileCheck consumes callback output and verifies begin/end pairing, task IDs, parallel IDs, return addresses, and event-specific status fields.

## Dependencies
- Header dependencies are `"callback.h"`, `<omp.h>`, `<stdio.h>`.
- Requires the OMPT callback test support header `callback.h`, including callback registration and formatted event output.
- Acts as a shared include target for schedule-specific wrapper files that define `SCHEDULE` before inclusion.

## Integration Points
- Integrates with `callback.h` and schedule-specific wrapper files that define `SCHEDULE` before including shared base headers.
- The observable contract is encoded as `FileCheck` comments, with variables capturing dynamic IDs and addresses instead of exact values.

## Risks
- Loop scheduling and return-address reporting can differ by compiler and optimization, so tests use symbolic schedule output and fuzzy address checks where needed.

## Test/Build Signals
- FileCheck prefixes/signals present: `CHECK-NOT`, `CHECK`, `CHECK-LOOP`.
- OMPT signal density: 4 distinct event names are referenced in the checks.
