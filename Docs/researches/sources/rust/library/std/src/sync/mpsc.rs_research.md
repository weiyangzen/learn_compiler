# Research: sources/rust/library/std/src/sync/mpsc.rs

## Purpose

`mpsc.rs` is the stable public multi-producer single-consumer channel API. It exposes asynchronous unbounded channels, bounded synchronous channels, sender/receiver wrappers, iterator adapters, and channel error types while delegating implementation to internal MPMC channels.

## Important APIs and Data Structures

- `Receiver<T>` wraps `mpmc::Receiver<T>` and is `Send` when `T: Send` but explicitly not `Sync`.
- `Sender<T>` wraps `mpmc::Sender<T>` and is cloneable, `Send`, and `Sync` when `T: Send`.
- `SyncSender<T>` wraps `mpmc::Sender<T>` for bounded/synchronous channel semantics.
- Iterators: `Iter<'a, T>`, `TryIter<'a, T>`, and `IntoIter<T>`.
- Errors: `SendError<T>`, `RecvError`, `TryRecvError`, `RecvTimeoutError`, and `TrySendError<T>`.
- Constructors: `channel<T>()` and `sync_channel<T>(bound)`.
- Sender methods include `send` and unstable `is_disconnected`.
- Sync sender methods include `send`, `try_send`, and internal `send_timeout`.
- Receiver methods include `try_recv`, `recv`, `recv_timeout`, unstable `recv_deadline`, `iter`, `try_iter`, and unstable `is_disconnected`.

## Control Flow

`channel()` creates an internal unbounded MPMC channel and wraps the halves in public MPSC types. `sync_channel(bound)` creates a bounded internal channel; bound zero maps to rendezvous semantics in the MPMC layer.

Public sends and receives are mostly direct delegation. Error conversions preserve legacy MPSC error names while using MPMC behavior underneath. Blocking receive waits until data arrives or all senders disconnect; buffered messages remain receivable after sender disconnection. Iterators repeatedly call `recv` or `try_recv` and terminate on any error.

## Dependencies

This file depends on `crate::sync::mpmc`, `Duration`, `Instant`, `fmt`, and `error`. The API surface is heavily annotated with Rust stability attributes and diagnostic items for standard library compatibility.

## Integration Points

This module is the public `std::sync::mpsc` facade. It integrates directly with internal MPMC channel flavors, including unbounded, bounded, and zero-capacity channels. The error and iterator types are part of stable user-facing Rust APIs, so they also integrate with trait implementations such as `Debug`, `Display`, `Error`, `From`, `Iterator`, and `IntoIterator`.

## Risks

The module must preserve historical MPSC semantics even though the implementation is MPMC internally. The receiver is intentionally not `Sync`; changing that would alter the single-consumer contract. Error wording, stability attributes, and conversion behavior are compatibility-sensitive. Successful send only guarantees the receiver was not already disconnected at that moment, except rendezvous sends on zero-capacity synchronous channels have stronger handoff semantics.

## Test and Build Signals

Signals include standard library channel tests for unbounded, bounded, and zero-bound channels; clone/drop disconnection behavior; iterator termination; timeout/deadline behavior; trait bounds for `Send`/`Sync`; and documentation tests for stable examples.
