# Research: sources/rust/library/core/src/io/util.rs

## Purpose
This file defines small core I/O utility types and constructors: empty readers, repeating readers, sink writers, chained readers, and limited readers. In `core`, these are data structures and accessors; actual `Read`/`Write` behavior is implemented by `std`.

## Important APIs/data structures
`Empty` is a zero-sized EOF reader/sink-like helper. `Repeat` stores a `byte: u8` to repeat. `Sink` is a zero-sized writer that consumes data. `Chain<T, U>` stores `first`, `second`, and `done_first` state for reader chaining. `Take<T>` stores `inner`, original `len`, and remaining `limit`. Constructors are `empty`, `repeat`, `sink`, hidden `chain`, and hidden `take`. `Chain` exposes `into_inner`, `get_ref`, and `get_mut`; `Take` exposes `limit`, `position`, `set_limit`, `into_inner`, `get_ref`, and `get_mut`.

## Control flow
Constructors initialize lightweight state. `Chain` accessors only expose wrapped readers. `Take::set_limit` resets both `len` and `limit`, making it equivalent to constructing a new limiter. `Take::position` derives bytes read as `len - limit`, so users can observe progress without mutating the underlying reader.

## Dependencies
The file depends on `crate::fmt` for `Repeat`'s non-exhaustive debug representation and standard stability/doc attributes. It intentionally references `std::io::Read` and `Write` in docs while keeping this core layer trait-free.

## Integration points
`core::io::mod` re-exports these types and constructors. `std::io` trait implementations consume the exposed internal fields and hidden constructors to implement `Read::chain`, `Read::take`, `io::empty`, `io::repeat`, and `io::sink` behavior.

## Risks
`Chain` and `Take` expose mutable access to internals, so callers can corrupt logical read state by moving the underlying reader independently of `done_first` or `limit`. `Take::position` depends on the invariant that `limit <= len`; `std` read implementations must maintain that invariant. Non-exhaustive public structs should not gain public construction assumptions beyond the constructors.

## Test/build signals
Tests should verify constructor state, `Debug`, `Default`, and accessor behavior in core, plus `std` integration tests for EOF, repeated bytes, sink writes, chaining transition from first to second, and take-limit accounting. Feature-gate and rustdoc tests validate which constructors are public or hidden.
