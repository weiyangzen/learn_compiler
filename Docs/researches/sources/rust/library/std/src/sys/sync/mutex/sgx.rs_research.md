# Research: sources/rust/library/std/src/sys/sync/mutex/sgx.rs

## Purpose
`mutex/sgx.rs` implements an SGX mutex using enclave wait queues and a spin-protected wait variable. It avoids exposing protected synchronization state directly to the host OS.

## Important APIs/Data Structures
- `Mutex { inner: OnceBox<SpinMutex<WaitVariable<bool>>> }`.
- `get()` lazily creates a pinned spin mutex wrapping a boolean lock flag.
- `lock()` uses `WaitQueue` helper `wait` until the flag can be set.
- unsafe `unlock()` clears the flag and wakes waiters.
- `try_lock()` uses `try_lock_or_false` and the boolean flag.
- `wait_variable()` exposes a wait variable for SGX condvars.

## Control Flow
On lock, the implementation enters the spin mutex and either sets the boolean if unlocked or waits through the SGX waitqueue until notification. Unlock clears the boolean and wakes a queued waiter. Condvars can use the same wait variable to atomically release and wait.

## Dependencies
- `crate::sys::pal::waitqueue::{SpinMutex, WaitQueue, WaitVariable, try_lock_or_false}`.
- `crate::sys::sync::OnceBox`.

## Integration Points
- Selected by `mutex/mod.rs` for Fortanix SGX.
- `condvar/sgx.rs` uses `Mutex::wait_variable()`.

## Risks
- Waitqueue semantics are central to avoiding missed wakeups inside the enclave.
- Lazy allocation must keep the wait variable pinned.
- Host scheduling can affect liveness even though state stays enclave-local.

## Test/Build Signals
- SGX test runs should include mutex contention and condvar interaction.
- Try-lock tests should cover both spin-lock contention and ordinary locked state.
