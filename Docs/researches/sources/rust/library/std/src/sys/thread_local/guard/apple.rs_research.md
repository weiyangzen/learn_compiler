# Research: sources/rust/library/std/src/sys/thread_local/guard/apple.rs

## Purpose
`thread_local/guard/apple.rs` enables TLS destructor execution on Apple platforms by installing a per-thread guard value whose destructor triggers Rust's TLS destructor list.

## Important APIs/Data Structures
- `enable()` is the public entry point.
- Uses a thread-local `Cell` or platform TLS slot to record whether the guard is active.
- Calls into `crate::sys::thread_local::destructors`.

## Control Flow
When a thread registers TLS destructors, `enable()` ensures the Apple-specific guard is installed for that thread. At thread exit, the guard's destructor invokes Rust's TLS destructor runner.

## Dependencies
- `crate::cell::Cell`.
- `crate::ptr`.
- `crate::sys::thread_local::destructors`.
- Apple TLS destructor behavior.

## Integration Points
- Used by the TLS destructor list implementation on Apple targets.
- Bridges platform thread-exit destructor hooks to Rust's destructor queue.

## Risks
- The guard must be installed once per thread and must not miss late destructor registrations.
- Apple destructor iteration limits can affect destructors that register additional TLS destructors.
- Pointer-level TLS guard setup is platform-specific and easy to break with ABI changes.

## Test/Build Signals
- Apple TLS tests should verify destructors run on spawned thread exit.
- Tests with destructors registering additional destructors should exercise platform iteration behavior.
