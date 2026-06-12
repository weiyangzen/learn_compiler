# Research: sources/rust/library/std/src/sync/mpmc/select.rs

## Purpose

`select.rs` defines the small selection-state data model shared by MPMC channel blocking operations and wakers.

## Important APIs and Data Structures

- `Token` carries flavor-specific temporary reservation data for array, list, and zero-capacity channels.
- `Operation` wraps a unique numeric operation identifier derived from the address of a per-operation variable.
- `Selected` encodes blocking state: `Waiting`, `Aborted`, `Disconnected`, or `Operation(Operation)`.

## Control Flow

Before blocking, a channel operation fills or registers a `Token`, creates an `Operation::hook` from its address, and stores it with a waker. The owning `Context` atomically moves from `Waiting` to one of the other `Selected` states. `From<usize>` and `Into<usize>` convert the enum to atomic storage values.

## Dependencies

The file depends on token types from `array`, `list`, and `zero` modules. It has no direct atomic dependency; atomics live in `context.rs` and waker code.

## Integration Points

Array, list, and zero channel flavors all use `Token` and `Operation` when registering blocked sends or receives. `Context` stores `Selected` as a `usize`, and wakers compare operation ids to complete specific blocked operations.

## Risks

`Operation::hook` relies on pointer addresses not colliding with reserved values `0`, `1`, and `2`; the assertion enforces that at runtime. The referenced token must outlive registration for the duration of blocking. Any new channel flavor must extend `Token` without breaking default initialization.

## Test and Build Signals

Signals include blocking channel tests that exercise operation selection, aborts from timeouts, disconnection wakeups, and debug assertions for operation ids. Build signals include all flavor token fields compiling after module changes.
