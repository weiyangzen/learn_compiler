# Research: sources/rust/library/std/src/sys/sync/thread_parking/id.rs

## Purpose
`thread_parking/id.rs` implements parking for platforms whose low-level park/unpark API addresses threads by thread ID. It stores the current thread ID while parked so another thread can unpark it.

## Important APIs/Data Structures
- `Parker { state: AtomicI8, thread: UnsafeCell<ThreadId> }`.
- States: `EMPTY`, `NOTIFIED`, and `PARKED`.
- Methods: `new`, `new_in_place`, unsafe `park`, unsafe `park_timeout`, and `unpark`.
- External functions: `current`, `park`, `park_timeout`, and `unpark` from `crate::sys::thread_parking`.

## Control Flow
A parking thread records its current thread ID, fences publication, then moves state to `PARKED` and calls the platform `park` function. `unpark` swaps in `NOTIFIED`; if the previous state was parked, it reads the stored thread ID and calls platform `unpark`. Timeouts restore state while preserving notifications that race with timeout.

## Dependencies
- Platform thread-ID parking functions.
- `UnsafeCell` for storing a mutable thread ID behind shared parker references.
- Atomic fences and acquire/release ordering.

## Integration Points
- Selected for NetBSD, Fortanix SGX, and SOLID ASP3 by `thread_parking/mod.rs`.
- Provides the `Parker` type used by public thread parking.

## Risks
- The thread ID must be published before state becomes visible as parked.
- Thread ID reuse or stale IDs would wake the wrong target if platform guarantees are weak.
- Unsafe cell access relies on the parker state machine preventing concurrent mutation/read hazards.

## Test/Build Signals
- Platform tests should cover unpark while parked and unpark before park.
- Timeout races should verify notifications are not lost.
