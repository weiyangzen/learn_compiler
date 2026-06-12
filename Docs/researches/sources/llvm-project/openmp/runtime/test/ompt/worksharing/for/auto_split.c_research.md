# Research: sources/llvm-project/openmp/runtime/test/ompt/worksharing/for/auto_split.c

## Purpose
Schedule-specific OMPT for-loop wrapper for `auto split` scheduling; it defines the schedule macro and includes the matching shared base body to reuse the callback contract.

## Important APIs/Data Structures
- Includes `"base_split.h"`.
- Defines macros `SCHEDULE`, `SCHED_OUTPUT`.

## Control Flow
- This file supplies helper declarations or shared test body code; control flow is determined by the including test source that defines required macros or calls the declared entry points.

## Dependencies
- Lit directive: `RUN: %libomp-compile-and-run | %sort-threads | FileCheck %S/base_split.h`.
- Lit directive: `RUN: %libomp-compile-and-run | %sort-threads | FileCheck --check-prefix=CHECK-LOOP %S/base_split.h`.
- Lit directive: `REQUIRES: ompt`.
- Lit directive: `XFAIL: gcc`.
- Header dependencies are `"base_split.h"`.

## Integration Points
- Integrates with `callback.h` and schedule-specific wrapper files that define `SCHEDULE` before including shared base headers.
- The observable contract is encoded as `FileCheck` comments, with variables capturing dynamic IDs and addresses instead of exact values.
- The lit pipeline sorts thread-tagged output before checking, reducing nondeterminism from concurrent callback emission.
- Schedule wrapper files integrate by defining `SCHEDULE`/`SCHED_OUTPUT` and including a shared base header, so the same callback contract is reused for each schedule family.

## Risks
- Loop scheduling and return-address reporting can differ by compiler and optimization, so tests use symbolic schedule output and fuzzy address checks where needed.
- Known expected failures are recorded with `XFAIL`, so a pass/fail transition should be interpreted with that lit metadata in mind.

## Test/Build Signals
- Build/run is driven by lit `RUN` lines: `RUN: %libomp-compile-and-run | %sort-threads | FileCheck %S/base_split.h`; `RUN: %libomp-compile-and-run | %sort-threads | FileCheck --check-prefix=CHECK-LOOP %S/base_split.h`.
- Requires `ompt`.
- Expected-failure metadata: `gcc`.
