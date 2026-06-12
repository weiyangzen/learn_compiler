# Research: sources/rust/library/std/src/sys/pal/itron/task.rs

## Purpose
Wraps ITRON task identity and priority service calls.

## Important APIs/Data Structures
Functions are `current_task_id`, `current_task_id_aborting`, `try_current_task_id`, `task_priority`, and `try_task_priority`.

## Control Flow
The `try_` functions allocate uninitialized output storage, call `get_tid` or `get_pri`, convert negative returns through `ItronError`, and assume-init the output on success. Non-try variants panic or abort through error helpers on failure.

## Dependencies
Depends on `abi`, `ItronError`, `fail`, `fail_aborting`, and `MaybeUninit`.

## Integration Points
Used by thread parking and other ITRON std internals that need the current task ID or priority.

## Risks
Correctness relies on kernel calls initializing output pointers on success. The aborting current-task path is used where panicking is unsafe. Passing invalid task IDs to priority queries propagates kernel errors.

## Test/Build Signals
Runtime signals include current task query, priority query for self and other tasks, and error propagation for invalid task IDs.
