# Research: sources/rust/library/std/src/sys/sync/rwlock/queue.rs

## Purpose
`rwlock/queue.rs` implements an allocation-free, adaptive reader-writer lock without relying on `pthread_rwlock_t`. It uses bounded spinning plus a lock-free stack/queue of waiter nodes and is designed to be writer-preferring and fast on platforms where OS rwlocks are unsuitable.

## Important APIs/Data Structures
- `RwLock { state: AtomicState }`.
- Pointer-tagged state bits: `LOCKED`, `QUEUED`, `QUEUE_LOCKED`, `DOWNGRADED`, `SINGLE`, and `NODE_MASK`.
- `Node` stores waiter type, current `Thread`, completion flag, and queue links.
- `AtomicLink` manages atomic `Node` links.
- Helpers include `write_lock`, `read_lock`, `find_tail_and_add_backlinks`, and `complete_all`.
- Public methods implement try/read/write locking, unlock, and downgrade.

## Control Flow
Fast paths attempt atomic state transitions after bounded spinning. On contention, a thread builds a stack `Node`, atomically links it into the waiter queue, parks itself, and retries when completed. Unlocking threads update reader counts or clear writer ownership, acquire the queue lock when needed, scan the waiter queue, and wake appropriate waiters. Downgrade requests mark state so queued readers can be released while preserving lock invariants.

## Dependencies
- `crate::thread::{self, Thread}` for storing and waking waiters.
- Atomic pointer operations and pointer provenance helpers.
- Bounded `spin_loop` for adaptive fast paths.

## Integration Points
- Selected by `rwlock/mod.rs` for Unix, Windows 7, SGX, Xous, and TeeOS targets where futex rwlock is not used.
- Provides the backend for public `std::sync::RwLock` on those targets.

## Risks
- Pointer tagging depends on node alignment and correct masking of low state bits.
- Stack waiter nodes require precise wake/completion before a waiting frame exits.
- Queue invariants are complex: tail caching, backlinks, queue lock release, and downgrade markers must stay consistent.
- Unfairness improves throughput but can affect latency under pathological contention.

## Test/Build Signals
- Heavy rwlock stress tests should cover reader floods, writer preference, downgrade, panic during queue handling, and waiter cancellation by wake.
- Miri/sanitizer-style checks are valuable for unsafe pointer manipulation, though target support may vary.
