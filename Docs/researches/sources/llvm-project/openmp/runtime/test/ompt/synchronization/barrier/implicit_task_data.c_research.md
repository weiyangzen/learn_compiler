# Research: sources/llvm-project/openmp/runtime/test/ompt/synchronization/barrier/implicit_task_data.c

## Purpose

Regression test for preserving `task_data` values between OMPT implicit parallel barrier begin, wait, and end callbacks. It uses a private callback implementation because the default `callback.h` output is not sufficient for the reported issue.

## Important APIs/Data Structures

- Private `on_ompt_callback_sync_region()` stores a unique ID in `task_data->value` at barrier begin.
- Private `on_ompt_callback_sync_region_wait()` prints the same `task_data` during wait begin/end.
- `on_ompt_callback_thread_begin()` assigns thread IDs with `ompt_get_unique_id()`.
- `ompt_start_tool()` registers the private callbacks.

## Control Flow

A four-thread parallel region runs; the master sleeps inside `#pragma omp master`, causing workers to wait at the implicit parallel barrier. The private callbacks emit task IDs for barrier begin, wait begin/end, and barrier end. FileCheck requires each thread's task ID to remain stable across the matching events.

## Dependencies

Requires OMPT, `<omp.h>`, `<omp-tools.h>`, standard I/O/inttypes headers, `<unistd.h>`, and `%sort-threads`. The file references an OpenMPToolsInterface issue in comments.

## Integration Points

This file bypasses the common callback tool for synchronization callbacks but still participates in lit as an OMPT runtime test. It directly validates the runtime's callback data lifetime contract.

## Risks

If `task_data` is cleared or replaced too early during barrier teardown, the check fails. The private callbacks also abort on unexpected sync-region kinds or endpoints, making the test strict about only seeing implicit parallel barriers.

## Test/Build Signals

Passing output shows callback registration success, stable per-thread task IDs across barrier begin/wait/end, null worker code pointers where expected, and a runtime shutdown line from `ompt_finalize()`.
