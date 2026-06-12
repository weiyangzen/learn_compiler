# Research: sources/llvm-project/openmp/runtime/test/ompt/synchronization/masked.c

## Purpose

Checks the OMPT masked callback path using a `master` construct in source. The file expects the runtime/tool output to report `ompt_event_masked_begin` and `ompt_event_masked_end` for the single executing thread.

## Important APIs/Data Structures

- `#pragma omp parallel num_threads(2)` creates the team.
- `#pragma omp master` selects one thread for the protected block.
- `print_fuzzy_address()` and `print_current_address()` validate begin and end code pointers.
- `ompt_get_thread_data()` is used for the final diagnostic print.

## Control Flow

A two-thread region enters a master-only block, increments `x`, and prints the callback return address. All threads then print a current address after the construct. FileCheck checks only the selected thread's masked begin/end callbacks and associated code pointers.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, and FileCheck. The test is XFAIL for GCC because GCC codegen does not call the runtime for this construct in the expected way.

## Integration Points

Exercises libomp's mapping of master/masked-like constructs to `ompt_callback_masked`, which is consumed by tools that track single-thread regions.

## Risks

The source uses `master` while checking masked events, so compiler/runtime mapping differences are the main risk. GCC bypass behavior is explicitly documented as XFAIL.

## Test/Build Signals

Passing output shows masked begin and end on the master thread with matching parallel/task IDs and code pointers tied to fuzzy/current address prints.
