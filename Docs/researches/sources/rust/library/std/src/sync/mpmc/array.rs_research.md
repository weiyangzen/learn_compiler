# Research: sources/rust/library/std/src/sync/mpmc/array.rs

## Purpose

`array.rs` implements the bounded positive-capacity flavor of the unstable MPMC channel. It uses a preallocated ring buffer based on Vyukov's bounded MPMC queue.

## Important APIs and Data Structures

- `Channel<T>` owns the boxed slot buffer, capacity, stamp constants, atomic head/tail indices, and sender/receiver `SyncWaker`s.
- `Slot<T>` stores an atomic stamp plus `UnsafeCell<MaybeUninit<T>>`.
- `ArrayToken` carries a reserved slot pointer and follow-up stamp between `start_send`/`write` and `start_recv`/`read`.
- Core operations include `with_capacity`, `try_send`, `send`, `try_recv`, `recv`, `len`, `capacity`, disconnection methods, and state queries.

## Control Flow

Send first reserves a slot by comparing tail with the slot stamp, advancing tail with `SeqCst` CAS, then `write` initializes the message and releases the updated stamp. Receive reserves by finding a slot whose stamp is one ahead of head, advances head, then `read` takes the message and releases the stamp for the next lap. Blocking paths register the current `Context` with the appropriate `SyncWaker`, recheck readiness, and park until selected, disconnected, aborted, or timed out.

## Dependencies

The file depends on MPMC `Context`, error types, `Operation`/`Selected`/`Token`, `Backoff`, `CachePadded`, `SyncWaker`, atomics, `UnsafeCell`, `MaybeUninit`, raw pointers, and `Instant`.

## Integration Points

`mpmc::sync_channel(cap)` selects this flavor when `cap > 0`. The public `Sender` and `Receiver` methods in `mpmc/mod.rs` delegate to this channel through reference-counted wrappers in `counter.rs`.

## Risks

The ring-buffer stamp protocol is highly sensitive to ordering, lap arithmetic, and mark-bit disconnection state. Unsafe reads/writes must match successful reservations exactly. Dropping the last receiver calls `discard_all_messages`, which assumes all other receivers are gone and can wait for in-flight senders. Incorrect wake registration can lose wakeups and deadlock.

## Test and Build Signals

Signals include MPMC channel tests for bounded capacity, full/empty state, timeouts, disconnection, cloning, and drop behavior. Miri and concurrency stress tests are especially valuable for slot initialization, destructor paths, and memory-ordering races.
