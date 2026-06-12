# Research: sources/rust/library/std/src/sys/sync/rwlock/futex.rs

## Purpose
`rwlock/futex.rs` implements a futex-backed reader-writer lock with writer preference. It packs reader count, write lock, and waiting flags into one atomic state word.

## Important APIs/Data Structures
- `RwLock { state: Futex, writer_notify: Futex }`.
- State constants: `READ_LOCKED`, `WRITE_LOCKED`, `MAX_READERS`, `READERS_WAITING`, `WRITERS_WAITING`, and `DOWNGRADE`.
- Helper predicates identify unlocked, write-locked, waiting-reader, waiting-writer, and read-lockable states.
- Public methods: `try_read`, `read`, unsafe `read_unlock`, `try_write`, `write`, unsafe `write_unlock`, and unsafe `downgrade`.

## Control Flow
Readers increment the state when no writer or queued writer blocks them. Writers CAS an unlocked state to `WRITE_LOCKED`; otherwise they set waiting flags and sleep on futexes. Unlock paths subtract reader counts or clear write ownership and wake either one writer or all eligible readers based on state. Downgrade atomically converts write ownership into one reader and wakes readers.

## Dependencies
- `crate::sys::futex::{Futex, Primitive, futex_wait, futex_wake, futex_wake_all}`.
- Acquire/release atomics.

## Integration Points
- Selected by `rwlock/mod.rs` for futex-capable targets.
- Provides the internal primitive for public `std::sync::RwLock`.

## Risks
- Reader-count overflow is guarded by `MAX_READERS`; failures must not wrap into write state.
- Wake policy is subtle because writer preference must avoid starving writers while still allowing reader batches.
- Unsafe unlock/downgrade require the caller to hold the matching lock mode.

## Test/Build Signals
- Tests should cover multi-reader, writer exclusion, downgrade, max-reader handling, and writer-preference contention.
- Futex stress tests should check wake-one vs wake-all transitions.
