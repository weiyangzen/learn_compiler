# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/nested_threadnum.c

## Purpose

A compact regression test for `thread_num` preservation in nested two-thread parallel regions. It verifies that implicit task begin/end callbacks report matching thread numbers for outer and inner tasks.

## Important APIs/Data Structures

- `omp_set_nested(1)` enables nested teams.
- Outer and inner `#pragma omp parallel num_threads(2)` constructs create four logical implicit tasks across levels.
- `print_frame(0)` triggers callback helper output needed for checking.

## Control Flow

The outer team synchronizes at a barrier and then both outer threads enter a nested two-thread team. Each inner task prints a frame, causing the callback tool to emit implicit task and parallel events. FileCheck binds outer and inner thread numbers and confirms each begin has a matching end with the same number.

## Dependencies

Requires OMPT, `<omp.h>`, `callback.h`, `%sort-threads`, and FileCheck.

## Integration Points

Focuses on the common callback tool's implicit task callback output and libomp's nested team thread-number bookkeeping.

## Risks

Because the test is intentionally minimal, it relies on callback output rather than additional synchronization after the inner region. Runtime changes that alter worker identity or output order must still satisfy the sorted FileCheck expectations.

## Test/Build Signals

Success is matching `thread_num` values on implicit task begin/end for the master, the outer worker, and inner worker threads.
