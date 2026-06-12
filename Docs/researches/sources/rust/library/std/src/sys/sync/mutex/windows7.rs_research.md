# Research: sources/rust/library/std/src/sys/sync/mutex/windows7.rs

## Purpose
`mutex/windows7.rs` implements a Windows 7 mutex backend using Win32 slim reader/writer locks in exclusive mode. It also exposes the raw SRW lock pointer needed by the Windows 7 condition variable backend.

## Important APIs/Data Structures
- `Mutex { srwlock: UnsafeCell<c::SRWLOCK> }`.
- `raw(&Mutex) -> *mut c::SRWLOCK` returns the native lock pointer.
- `new()` initializes with `c::SRWLOCK_INIT`.
- `lock()` calls `AcquireSRWLockExclusive`, `try_lock()` calls `TryAcquireSRWLockExclusive`, and unsafe `unlock()` calls `ReleaseSRWLockExclusive`.

## Control Flow
The SRW lock is initialized statically. Lock methods delegate directly to the Win32 exclusive SRW APIs. Condition variables receive the raw pointer and let the OS release/reacquire the SRW lock during sleeps.

## Dependencies
- `crate::sys::c` Win32 bindings.
- `UnsafeCell` for interior mutability of the native SRW object.

## Integration Points
- Selected by `mutex/mod.rs` for Windows 7 vendor targets.
- `condvar/windows7.rs` imports `mutex::raw`.

## Risks
- SRW locks are not recursive; recursive use deadlocks or violates Win32 expectations.
- Unsafe unlock requires ownership by the current thread.
- Raw pointer exposure must remain internal to compatible Windows condvar code.

## Test/Build Signals
- Windows 7 builds should verify SRW APIs are linked.
- Mutex and condvar tests should exercise raw SRW lock handoff.
