# Research: sources/rust/library/std/src/sys/sync/condvar/windows7.rs

## Purpose
`condvar/windows7.rs` provides a Windows 7-compatible condition variable implementation using Win32 `CONDITION_VARIABLE` with SRWLOCK-backed mutexes. It bridges Rust's internal mutex wrapper to the native sleep/wake API.

## Important APIs/Data Structures
- `Condvar { inner: UnsafeCell<c::CONDITION_VARIABLE> }`.
- `new()` initializes with `c::CONDITION_VARIABLE_INIT`.
- `wait()` and `wait_timeout()` call `SleepConditionVariableSRW`.
- `notify_one()` calls `WakeConditionVariable`; `notify_all()` calls `WakeAllConditionVariable`.
- `mutex::raw(mutex)` exposes the underlying `SRWLOCK`.

## Control Flow
Wait functions pass the native condition variable pointer and raw SRW lock to Win32. The OS releases the SRW lock while sleeping and reacquires it before return. Timed waits convert `Duration` to a Windows timeout value and report success based on the Win32 return code.

## Dependencies
- `crate::sys::c` Win32 bindings.
- `crate::sys::sync::{Mutex, mutex}` for raw SRW lock access.
- `UnsafeCell` for interior mutability of the native object.

## Integration Points
- Selected by `condvar/mod.rs` for `target_os = "windows"` plus `target_vendor = "win7"`.
- Coupled to `mutex/windows7.rs`, which uses `SRWLOCK`.

## Risks
- The raw mutex must be an SRW lock and must be held by the current thread.
- Timeout conversion needs to handle very large durations according to Windows wait limits.
- Windows condition variables can wake spuriously, so callers must loop on predicates.

## Test/Build Signals
- Windows 7 target builds should verify linkage to `SleepConditionVariableSRW`.
- Runtime tests should cover wait, timeout, notify-one, and notify-all with SRW-backed mutexes.
