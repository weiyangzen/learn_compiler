# Research: sources/rust/library/std/src/sys/sync/thread_parking/darwin.rs

## Purpose
`thread_parking/darwin.rs` implements thread parking on Apple platforms using Grand Central Dispatch semaphores. It provides the low-level park/unpark primitive used by `std::thread::park`.

## Important APIs/Data Structures
- `Parker { state: AtomicI8, semaphore: Atomic<dispatch_semaphore_t> }`.
- States: `EMPTY`, `NOTIFIED`, and `PARKED`.
- FFI functions include `dispatch_semaphore_create`, `dispatch_semaphore_wait`, `dispatch_semaphore_signal`, `dispatch_release`, and `dispatch_time`.
- Methods: `new_in_place`, unsafe `park`, unsafe `park_timeout`, `unpark`, and `Drop`.

## Control Flow
`park` consumes a preexisting notification if present; otherwise it marks the parker parked and waits on a dispatch semaphore. `park_timeout` uses `dispatch_time` to compute a deadline and returns after signal or timeout, fixing state afterward. `unpark` sets `NOTIFIED` and signals the semaphore if the previous state was parked. Drop releases the created semaphore.

## Dependencies
- Darwin libdispatch semaphore APIs.
- Atomics with acquire/release ordering.
- `Pin<&Self>` to keep parker address stable.

## Integration Points
- Selected by `thread_parking/mod.rs` for Apple targets outside Miri.
- Used by the platform-independent thread parking layer and public `Thread::park/unpark`.

## Risks
- Semaphore creation and release must match exactly to avoid leaks.
- Timeout state repair must handle races with `unpark`.
- This backend is disabled for Miri because libdispatch behavior is not modeled there.

## Test/Build Signals
- Apple builds should test park/unpark before and after parking plus timeout races.
- Leak checks should cover repeated parker construction/destruction.
