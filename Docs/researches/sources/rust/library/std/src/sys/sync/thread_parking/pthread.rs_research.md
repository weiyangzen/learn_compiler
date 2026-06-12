# Research: sources/rust/library/std/src/sys/sync/thread_parking/pthread.rs

## Purpose
`thread_parking/pthread.rs` implements a parker using a pthread mutex and condition variable. It is the fallback for Unix-family targets without a more specialized parker.

## Important APIs/Data Structures
- `Parker { state: AtomicUsize, mutex: pal::Mutex, condvar: pal::Condvar }`.
- States: `EMPTY`, `PARKED`, and `NOTIFIED`.
- Methods: `new_in_place`, unsafe `park`, unsafe `park_timeout`, and `unpark`.

## Control Flow
`park` consumes a notification if available; otherwise it locks the PAL mutex, marks the state parked, and waits on the condvar until `unpark` changes state. Timed parking waits until a computed deadline and repairs state on timeout. `unpark` sets `NOTIFIED` and signals the condvar when necessary.

## Dependencies
- `crate::sys::pal::sync` pthread mutex/condvar wrappers.
- Atomics and `Pin<&Self>`.
- `Duration` and instant/deadline support through the PAL condvar.

## Integration Points
- Selected by `thread_parking/mod.rs` for Unix-family and TeeOS targets not covered by specialized backends.
- Supports public thread park/unpark and synchronization queues.

## Risks
- The atomic state and pthread condvar mutex must be kept consistent to avoid lost notifications.
- Timeout conversion and spurious wakeups require loops around the state predicate.
- `new_in_place` must properly initialize non-movable pthread primitives at a stable address.

## Test/Build Signals
- Pthread target tests should cover notification token semantics and spurious wake tolerance.
- Timed park tests should validate timeout without consuming later notifications.
