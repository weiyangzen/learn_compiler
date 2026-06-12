# Research: sources/llvm-project/polly/lib/Transform/FlattenSchedule.cpp

## Purpose

`FlattenSchedule.cpp` is the SCoP pass wrapper for the schedule-flattening algorithm. It is intended for debugging and unit-test readability, not production optimization.

## Important APIs and Data Structures

- `polly::runFlattenSchedulePass(Scop &S)` is the pass entry point.
- `PollyPrintFlattenSchedule` controls textual before/after schedule output.
- Internal `printSchedule` prints every ISL map in a union schedule.

## Control Flow

The pass keeps the shared ISL context alive, obtains the old schedule, intersects it with the SCoP domains, calls `flattenSchedule`, gists the new schedule by the domains, and installs it with `S.setSchedule`. When printing is enabled, it emits the original and final schedules with region and function names.

## Dependencies

The file depends on Polly `FlattenSchedule.h`, `FlattenAlgo.h`, `Options`, `ScopInfo`, `ISLOStream`, `ISLTools`, and `PollyDebug`. It uses LLVM command-line and raw output facilities through the included Polly/LLVM headers.

## Integration Points

This wrapper connects the standalone flattening algorithm to mutable SCoP state. It can be used in Polly pipelines or tests that want simplified scatter dimensions for inspection.

## Risks

Although intended for debugging, it still mutates the SCoP schedule. Applying it in a production pipeline could alter downstream behavior if flattening exposes an algorithmic bug. The pass restricts and gists by domains to avoid irrelevant schedule pieces, but incorrect domains would affect the resulting schedule. The old schedule must stay alive while ISL references are used, hence the explicit shared context retention.

## Test and Build Signals

Tests should verify before/after printed schedules, unchanged schedules when flattening is impossible, and correct `S.setSchedule` behavior after domain restriction/gisting. Build signals include linkage with `FlattenAlgo.cpp` and ISL streaming helpers.
