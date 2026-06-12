# Research: sources/rust/src/tools/miri/src/clock.rs

## Purpose
This file implements Miri's monotonic clock abstraction and timeout deadline conversion. It supports both host-backed time when communication is allowed and deterministic virtual time when isolation is enabled.

## Important APIs/data structures
`Instant` wraps either a host `std::time::Instant` or a virtual nanosecond counter. `MonotonicClock` stores a host epoch or a `Cell<u128>` virtual time. `Deadline` represents monotonic or real-time deadlines. `TimeoutClock` selects monotonic versus system clock, and `TimeoutStyle` selects relative versus absolute interpretation.

## Control flow
`MonotonicClock::new` chooses host or virtual mode based on `communicate`. In virtual mode, `tick` advances by `NANOSECONDS_PER_BASIC_BLOCK`, and `sleep` advances by the requested duration without blocking. In host mode, `tick` is a no-op and `sleep` delegates to `std::thread::sleep`. `MiriMachine::timeout` computes the chosen clock's zero point, then adds the requested duration using lossy overflow handling.

## Dependencies
The file uses `std::time::{Duration, Instant, SystemTime}` and `Cell` for interior mutation of virtual time. It extends `MiriMachine` and uses `self.communicate()` and `self.monotonic_clock` from the machine state.

## Integration points
Timeout support for blocking operations, sleeps, and synchronization primitives should go through `MiriMachine::timeout` so isolation mode gets deterministic monotonic behavior. Real-time deadlines assert host communication because they cannot be simulated deterministically under isolation.

## Risks
Host and virtual instants must not be mixed; `duration_since` panics if kinds differ. Virtual sleep can panic if the `u128` counter overflows. `add_lossy` intentionally degrades overflowing host/system deadlines to a one-hour addition, so extremely large timeouts are approximate.

## Test/build signals
The comments reference `tests/pass/shims/time-with-isolation*.rs` as calibration and behavior coverage. Build coverage comes from all shim users of timeout and sleep APIs under both isolated and host-communication configurations.
