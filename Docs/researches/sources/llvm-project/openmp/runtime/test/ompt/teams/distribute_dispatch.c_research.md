# Research: sources/llvm-project/openmp/runtime/test/ompt/teams/distribute_dispatch.c

## Purpose
OMPT teams test for `distribute_dispatch` behavior, validating callback reporting for teams/distribute/parallel-team constructs and their implicit task context.

## Important APIs/Data Structures
- Includes `"callback.h"`.
- Defines macros `WORK_SIZE`.
- Relies on the OMPT callback harness in `callback.h` for thread/task IDs, callback registration, frame printing, and fuzzy return-address output.
- Key OMPT events checked include `ompt_event_distribute_begin`, `ompt_event_distribute_chunk_begin`.
- OpenMP constructs exercised include `#pragma omp teams num_teams(4) thread_limit(1)`, `#pragma omp distribute dist_schedule(static, WORK_SIZE / 4)`.

## Control Flow
- Execution starts in `main`, configures any requested OpenMP runtime settings, then enters the construct under test through the listed pragmas.
- For OMPT tests, FileCheck consumes callback output and verifies begin/end pairing, task IDs, parallel IDs, return addresses, and event-specific status fields.

## Dependencies
- Lit directive: `RUN: %libomp-compile-and-run | %sort-threads | FileCheck %s`.
- Lit directive: `REQUIRES: ompt`.
- Lit directive: `UNSUPPORTED: gcc`.
- Header dependencies are `"callback.h"`.
- Requires the OMPT callback test support header `callback.h`, including callback registration and formatted event output.

## Integration Points
- Integrates with `callback.h`, libomp lit substitutions, and FileCheck checks for teams, parallel, implicit-task, and work/distribute events.
- The observable contract is encoded as `FileCheck` comments, with variables capturing dynamic IDs and addresses instead of exact values.
- The lit pipeline sorts thread-tagged output before checking, reducing nondeterminism from concurrent callback emission.

## Risks
- Teams constructs can vary by compiler lowering and target support, so check patterns focus on callback shape and IDs while avoiding fixed device scheduling assumptions.
- Compiler/runtime support is explicitly constrained by `UNSUPPORTED` directives; expanding support may require revisiting expected callback or codegen behavior.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile-and-run | %sort-threads | FileCheck %s`.
- Requires `ompt`.
- Unsupported configurations include `gcc`.
- FileCheck prefixes/signals present: `CHECK-NOT`, `CHECK`, `CHECK-SAME`.
- OMPT signal density: 2 distinct event names are referenced in the checks.
