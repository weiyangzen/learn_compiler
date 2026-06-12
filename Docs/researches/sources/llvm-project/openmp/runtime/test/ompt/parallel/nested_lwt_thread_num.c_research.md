# Research: sources/llvm-project/openmp/runtime/test/ompt/parallel/nested_lwt_thread_num.c

## Purpose

Checks `ompt_get_task_info()` thread-number reporting through a worker thread that enters two serialized nested regions. The important behavior is that the worker has `thread_num=1` in the outer two-thread team but `thread_num=0` as the master of each serialized nested region.

## Important APIs/Data Structures

- Local `print_task_info_at()` wraps `ompt_get_task_info()` and prints task type, parallel ID, task ID, and `thread_num`.
- `format_task_type()` and `ompt_get_thread_data()` are supplied by `callback.h`.
- `#pragma omp critical` serializes diagnostic output.
- Nested `#pragma omp parallel num_threads(1)` constructs create serialized levels.

## Control Flow

A two-thread parallel region starts, synchronizes, and only worker thread 1 enters the nested checks. It prints the current task info in the outer region, then inside two one-thread nested regions, and finally walks ancestor levels 0, 1, and 2 to prove the thread number values are 0, 0, and 1 respectively.

## Dependencies

Requires OMPT, `callback.h`, `<omp.h>`, and a compiler supporting the noinline attribute used to avoid an ICC issue.

## Integration Points

Targets the OMPT task-info API rather than only callback text. It integrates with the common callback tool for task type formatting and thread identity while exercising serialized nested parallel behavior.

## Risks

Incorrect propagation of `thread_num` through serialized teams would make ancestor-level reports look like the physical worker thread rather than the nested team master. Output ordering is controlled with a critical region but still relies on FileCheck matching a single worker path.

## Test/Build Signals

FileCheck passes when initial task and parallel callbacks appear, the worker implicit task has `thread_num=1`, the two serialized implicit tasks report `thread_num=0`, and ancestor traversal preserves those values.
