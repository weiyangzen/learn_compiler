# Research: sources/rust/library/std/src/sync/mpmc/zero.rs

## Purpose

`zero.rs` implements the zero-capacity MPMC channel flavor, also called a rendezvous channel. A send succeeds only by pairing directly with a receive, and no messages are buffered inside the channel.

## Important APIs and Data Structures

- `ZeroToken(*mut ())` stores an operation packet pointer in the generic channel `Token`.
- `Packet<T>` is the handoff slot with `on_stack`, `ready: AtomicBool`, and `msg: UnsafeCell<Option<T>>`.
- `Packet::empty_on_stack()` prepares a receiver-owned stack packet.
- `Packet::message_on_stack(msg)` prepares a sender-owned stack packet.
- `Packet::wait_ready()` spins until the peer marks the packet ready.
- `Inner` stores sender and receiver `Waker`s and `is_disconnected`.
- `Channel<T>` wraps `Inner` in a `Mutex` and marks ownership of `T` with `PhantomData<T>`.
- Main methods: `new`, unsafe `write`, unsafe `read`, `try_send`, `send`, `try_recv`, `recv`, `disconnect`, `len`, `capacity`, `is_empty`, `is_full`, and `is_disconnected`.

## Control Flow

Nonblocking send locks the channel, tries to select a waiting receiver, writes into that receiver packet if found, or returns `Full`/`Disconnected`. Blocking send registers a sender operation with a stack packet containing the message, notifies receivers, drops the lock, and waits in the current `Context`. On timeout or disconnect it unregisters and recovers the message; on successful operation it waits until the receiver has read the stack packet.

Nonblocking receive mirrors the sender path: it selects a waiting sender and reads that sender packet, or returns `Empty`/`Disconnected`. Blocking receive registers an empty stack packet, notifies senders, waits, then reads the message written by the selected sender.

Heap packets are supported by the unsafe `read`/`write` token interface: non-stack packets wait for readiness and are dropped after reading. Disconnect sets `is_disconnected` and wakes both sender and receiver wakers.

## Dependencies

This channel flavor depends on MPMC `Context`, `Operation`, `Selected`, `Token`, channel error types, `Backoff`, `Waker`, `Mutex`, atomics, `Instant`, raw pointers, `UnsafeCell`, and `PhantomData`.

## Integration Points

The public `sync_channel(0)` behavior in `std::sync::mpsc` and internal MPMC APIs use this rendezvous implementation. It integrates with the generic select/token machinery through `ZeroToken` and with blocking operations through `Context` and `Waker`.

## Risks

The core risks are pointer lifetime and synchronization correctness. Stack packets must remain valid while the peer uses them, and abort/disconnect paths must unregister before the stack frame is destroyed. The `ready` atomic is the handoff synchronization point for message visibility and packet destruction. Since capacity is always zero, `len` and `is_empty` always report no buffered messages while `is_full` always reports true; callers must not interpret these as queued-message state.

## Test and Build Signals

Signals include rendezvous channel tests where send blocks until receive, receive blocks until send, `try_send` reports `Full` without a receiver, timeout paths return the original message/receiver state, disconnect wakes both sides, and Miri or sanitizer-style runs do not detect invalid packet access.
