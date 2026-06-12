# Research: sources/llvm-project/openmp/runtime/src/ompt-event-specific.h

## Purpose
This header records which OMPT events this runtime implements and what `ompt_set_callback` should report for each event. It maps mandatory, optional, target, synchronization, task, and lock callbacks to OMPT registration status values.

## Important APIs/data structures
The main macros are `ompt_event_implementation_status(e)`, `ompt_event_UNIMPLEMENTED`, `ompt_event_MAY_CONVENIENT`, `ompt_event_MAY_ALWAYS`, and `ompt_event_MAY_ALWAYS_OPTIONAL`. It defines `*_implemented` macros for each callback, such as `ompt_callback_thread_begin_implemented`, `ompt_callback_parallel_begin_implemented`, `ompt_callback_sync_region_implemented`, and `ompt_callback_target_map_implemented`.

## Control flow
There is no runtime control flow. Preprocessor logic uses `OMPT_OPTIONAL` to make optional callbacks report either always-implemented or unimplemented, and token-pasting lets `ompt_set_callback` query the status for a callback name.

## Dependencies
The values expand to OMPT enum constants such as `ompt_set_never`, `ompt_set_sometimes`, and `ompt_set_always`, which come from `omp-tools.h` through the including path. `ompt-internal.h` includes this file before building callback tables.

## Integration points
`ompt-general.cpp` uses `ompt_event_implementation_status(event_name)` in `ompt_set_callback()` to return the correct registration result. `ompt-internal.h` and the OMPT event macro lists provide the callback names this status table must cover.

## Risks
Incorrect status values can mislead tools about callback availability. Optional callbacks are globally tied to `OMPT_OPTIONAL`, so a mismatch between status and actual call sites would create silent tooling gaps. Target map callbacks are explicitly unimplemented and should not be reported otherwise without matching runtime support.

## Test/build signals
OMPT callback registration tests should check the returned `ompt_set_result_t` for mandatory, optional, and unimplemented callbacks under both `OMPT_OPTIONAL` settings. Compile coverage ensures every event in `FOREACH_OMPT_EVENT` has a corresponding status macro.
