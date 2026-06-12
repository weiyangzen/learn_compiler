# Research: sources/rust/library/std/src/sync/mpmc/waker.rs

## Purpose

`waker.rs` implements the internal wake-up queues used by MPMC channel operations. It tracks blocked channel/select operations, chooses a compatible blocked operation, stores handoff packets, and unparks waiting threads.

## Important APIs and Data Structures

- `Entry` records an `Operation`, an optional raw `packet`, and the blocked thread `Context`.
- `Waker` owns two vectors: `selectors` for selectable channel operations and `observers` for operations waiting for readiness notifications.
- `Waker::register()` and `register_with_packet()` enqueue a blocked operation.
- `Waker::unregister()` removes a previously registered operation.
- `Waker::try_select()` selects and wakes one operation from a different thread.
- `Waker::notify()` wakes observer entries.
- `Waker::disconnect()` wakes selectors and observers with a disconnected result.
- `SyncWaker` wraps `Waker` in `Mutex<Waker>` and tracks emptiness with an `AtomicBool`.
- `current_thread_id()` derives a stable per-thread id from a thread-local address.

## Control Flow

Blocking channel code registers an operation with a `Context`. When another operation may make progress, `try_select()` scans selectors, skips entries owned by the current thread, tries to mark a candidate context as selected, stores its packet pointer, unparks it, and removes it from the selector queue.

Observers are drained by `notify()`, which attempts to select each observer operation and unpark successful selections. Disconnect notification marks selectors as `Selected::Disconnected` but leaves selector entries in place so the blocked owner can unregister and clean up any packet it owns.

`SyncWaker::notify()` first checks `is_empty` to avoid taking the mutex on common empty paths, then locks, rechecks, runs `try_select()` and `notify()`, and updates the atomic emptiness flag.

## Dependencies

The file depends on internal MPMC `Context`, `Operation`, and `Selected`, plus `Mutex`, `AtomicBool`, raw pointer utilities, vectors, and thread-local storage. It assumes `Context` can clone, compare thread ids, atomically select a result, store a packet pointer, and unpark its thread.

## Integration Points

`Waker` is used by channel flavors such as zero-capacity rendezvous channels to pair senders with receivers. `SyncWaker` provides a lock-protected variant for channel structures that need cross-thread notification without exposing `Waker` mutation directly.

## Risks

The raw packet pointer is intentionally untyped and relies on the channel flavor to keep the pointed storage alive until the selected thread consumes it. Selecting the current thread is avoided to prevent self-wake races. Entries left in the selector list during disconnect require owners to unregister; failing to do so would trip `Drop` debug assertions. The `is_empty` atomic is an optimization and must stay consistent with the locked vectors.

## Test and Build Signals

Useful signals include channel/select stress tests with many blocked senders and receivers, disconnect while blocked, timeout/abort unregister paths, and debug builds that exercise `Drop` assertions for empty waker queues.
