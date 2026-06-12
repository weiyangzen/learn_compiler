# Research: sources/rust/library/std/src/sys/sync/thread_parking/futex.rs

## Purpose
`thread_parking/futex.rs` implements parker support with the internal futex abstraction. It uses a small atomic state machine to represent empty, notified, and parked states.

## Important APIs/Data Structures
- `Parker { futex: Futex }` with `SmallFutex` storage.
- States: `EMPTY`, `NOTIFIED`, and `PARKED`.
- Methods: `new_in_place`, unsafe `park`, unsafe `park_timeout`, and `unpark`.

## Control Flow
`park` tries to consume `NOTIFIED`; if none exists, it stores `PARKED` and waits on the futex until a notification changes the state. `park_timeout` follows the same pattern with a bounded futex wait and resets state on timeout. `unpark` swaps state to `NOTIFIED` and wakes one futex waiter if the old state was `PARKED`.

## Dependencies
- `crate::sys::futex::{SmallFutex, SmallPrimitive, futex_wait, futex_wake}`.
- Atomic acquire/release ordering.
- `Pin<&Self>` for address stability.

## Integration Points
- Selected by `thread_parking/mod.rs` for futex-capable targets.
- Supports public thread parking and queue-based synchronization algorithms.

## Risks
- Lost wakeups are avoided by the state machine; changes to ordering can break that guarantee.
- Timeout races must not erase a concurrent notification.
- Futex wait equality depends on the exact `PARKED` value.

## Test/Build Signals
- Park/unpark stress tests should cover unpark-before-park, unpark-during-park, and timeout races.
- Futex target builds verify availability of small futex primitives.
