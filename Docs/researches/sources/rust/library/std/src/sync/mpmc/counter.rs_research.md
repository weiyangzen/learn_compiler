# Research: sources/rust/library/std/src/sync/mpmc/counter.rs

## Purpose

`counter.rs` implements the shared reference-counting layer for MPMC channel flavors. It tracks sender and receiver handle counts and deallocates the channel when both sides have released their last handles.

## Important APIs and Data Structures

- `Counter<C>` stores atomic sender count, atomic receiver count, a `destroy` handshake flag, and the internal channel value.
- `counter::new` boxes a `Counter` and returns raw-pointer-backed `Sender<C>` and `Receiver<C>` wrappers.
- `Sender<C>::acquire/release` and `Receiver<C>::acquire/release` clone and drop handles, invoking supplied disconnection callbacks for last-handle drops.

## Control Flow

Clone increments the relevant count with relaxed ordering and aborts on extreme overflow. Release decrements with `AcqRel`; if the old count was one, it runs the caller-provided disconnect function on the channel. The first side to reach zero sets `destroy`; the second side observes it already set and drops the boxed `Counter`.

## Dependencies

The file depends on atomics, `ops::Deref`, and `process::abort` for count overflow. It is generic over the concrete channel flavor and does not know flavor-specific disconnection details.

## Integration Points

`mpmc/mod.rs` wraps every array, list, or zero channel in this counter. Public `Sender::drop` and `Receiver::drop` supply flavor-specific disconnect closures. Clone and `same_channel` behavior rely on pointer equality in these wrappers.

## Risks

Raw-pointer ownership must ensure exactly one `Box::from_raw` after both sides are gone. The disconnect callback for the last receiver may have extra safety preconditions, so release ordering matters. Count overflow handling intentionally aborts rather than trying to recover from forgotten clones.

## Test and Build Signals

Signals include clone/drop tests for senders and receivers, disconnection when last peer drops, no leaks or double-frees under Miri, and stress tests that repeatedly clone, drop, and exchange messages across all channel flavors.
