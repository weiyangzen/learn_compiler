# Research: sources/rust/library/std/src/sys/sync/condvar/pthread.rs

## Purpose
`condvar/pthread.rs` implements `Condvar` using pthread condition variables. It lazily allocates the non-movable pthread object so the Rust `Condvar` wrapper can remain movable and const-initializable.

## Important APIs/Data Structures
- `Condvar { inner: OnceBox<pal::Condvar>, mutex: Atomic<usize> }`.
- `pal()` lazily constructs and pins the platform `pal::Condvar`.
- `verify(mutex)` records the first mutex address and panics if the condvar is later used with a different mutex.
- `notify_one()`, `notify_all()`, `wait()`, and `wait_timeout()` delegate to `pal::Condvar`.

## Control Flow
On first use, `OnceBox` allocates the pthread condvar. Wait operations verify that the same mutex is used across calls, then delegate to the PAL wait methods, which atomically unlock and relock the pthread mutex. Timed waits compute an absolute deadline using `Instant::now() + dur`.

## Dependencies
- `crate::sys::pal::sync as pal` for pthread mutex/condvar bindings.
- `crate::sys::sync::{Mutex, OnceBox}`.
- Atomics for mutex identity tracking.

## Integration Points
- Selected for Unix-family and TeeOS condvar targets.
- Works with `mutex/pthread.rs`, whose `Mutex::pal()` returns the matching pinned pthread mutex.

## Risks
- Using one condvar with multiple mutexes is rejected because pthread behavior can be undefined or non-portable.
- Lazy allocation can fail only by allocation panic; backend code assumes the pinned `pal::Condvar` remains valid.
- Timeout correctness depends on PAL clock selection and deadline conversion.

## Test/Build Signals
- Pthread target tests should cover repeated use with one mutex and panic on a second mutex.
- Timeout tests should verify finite waits return false without losing later notifications.
