# Research: sources/rust/library/std/src/sync/mpmc/list.rs

## Purpose

`list.rs` implements the unbounded MPMC channel flavor as a linked list of fixed-size blocks. It provides asynchronous sends with no capacity limit and blocking receives.

## Important APIs and Data Structures

- `Channel<T>` stores head/tail positions, receiver `SyncWaker`, and marker state.
- `Block<T>` contains an array of slots plus an atomic next-block pointer; each block holds `BLOCK_CAP` messages.
- `Slot<T>` stores message memory and state bits `WRITE`, `READ`, and `DESTROY`.
- `Position<T>` tracks an atomic block pointer and atomic index.
- `ListToken` passes reserved block/offset information from reservation to read/write.

## Control Flow

Send reserves the next tail index, lazily allocating the first block or the next block at block boundaries, then writes the message and marks the slot written. Receive advances head if a message is available, waits for block initialization if a sender is mid-install, then `read` waits for the write bit, takes the message, and destroys blocks when their last slot is consumed. If no message is ready, receive registers its `Context`, rechecks readiness, and parks until a sender or disconnection wakes it.

## Dependencies

The file depends on MPMC `Context`, errors, select tokens, `Backoff`, `CachePadded`, `SyncWaker`, atomics, raw pointers, `UnsafeCell`, `MaybeUninit`, `PhantomData`, and `Instant`.

## Integration Points

`mpmc::channel()` selects this flavor. Public sender/receiver methods delegate to it through `counter.rs`. It shares selection and wakeup machinery with bounded and zero-capacity flavors.

## Risks

Block allocation, half-initialized first block state, and block destruction are unsafe and race-prone. The mark bit in indices encodes disconnection and cross-block state; wrong arithmetic can leak blocks, double-free, or lose messages. Destructor panics can leak remaining messages by design. Lost receiver wakeups would cause indefinite blocking.

## Test and Build Signals

Signals include unbounded MPMC tests for FIFO behavior, multi-producer/multi-consumer delivery, disconnection after buffered messages drain, `len` accuracy, and drop cleanup. Miri is useful for the half-initialized block path and raw-pointer destruction invariants.
