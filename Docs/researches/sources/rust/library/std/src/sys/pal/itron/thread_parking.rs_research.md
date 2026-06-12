# Research: sources/rust/library/std/src/sys/pal/itron/thread_parking.rs

## Purpose
Implements thread parking primitives on ITRON using task sleep and wake service calls.

## Important APIs/Data Structures
`ThreadId` is `abi::ID`. `current` re-exports `current_task_id_aborting`. Public functions are `park`, `park_timeout`, and `unpark`.

## Control Flow
`park` calls `slp_tsk` and treats normal wake or forced release as success. `park_timeout` calls `tslp_tsk` through `with_tmos` and accepts success, forced release, or timeout. `unpark` calls `wup_tsk` and ignores errors that can occur when waking destroyed, unrelated, or already queued tasks.

## Dependencies
Depends on ITRON ABI sleep/wake calls, `expect_success_aborting`, timeout splitting from `time.rs`, and `Duration`.

## Integration Points
Used by std thread parking on ITRON targets, likely beneath synchronization primitives and `thread::park`.

## Risks
Unexpected kernel errors abort the process. `unpark` intentionally ignores several object-state errors, trading strictness for tolerance of races with task destruction. Timeout precision depends on `with_tmos` microsecond conversion.

## Test/Build Signals
Runtime tests should cover park/unpark, timeout expiration, forced release handling, waking a destroyed task, and repeated wake calls.
