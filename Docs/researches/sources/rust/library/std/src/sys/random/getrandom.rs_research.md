# Research: sources/rust/library/std/src/sys/random/getrandom.rs

## Purpose
Provides a simple backend around libc `getrandom` for targets where that call is directly available.

## Important APIs and Data Structures
Exports `fill_bytes(&mut [u8])`.

## Control Flow
Loops until the slice is fully filled, calling `libc::getrandom` with flags `0` and advancing by the returned byte count. It asserts the return value is not `-1`.

## Dependencies
Depends on libc `getrandom`.

## Integration Points
Selected by `random/mod.rs` for Horizon and Cygwin.

## Risks
Does not explicitly handle zero-length progress or EINTR; it relies on platform semantics and panics on syscall failure.

## Test and Build Signals
No local tests; target runtime behavior is the main validation.
