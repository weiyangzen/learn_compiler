# Research: sources/rust/library/std/src/sys/random/vxworks.rs

## Purpose
Provides random bytes on VxWorks using secure RNG initialization and byte generation APIs.

## Important APIs and Data Structures
Exports `fill_bytes`; uses atomic `RNG_INIT` to cache successful `randSecure` readiness.

## Control Flow
Before generating bytes, it loops on `libc::randSecure`: negative panics, positive marks initialized, zero sleeps briefly and retries. Then it calls `libc::randABytes` in chunks capped at `c_int::MAX`, asserting nonnegative results and advancing the destination.

## Dependencies
Depends on VxWorks libc `randSecure`, `randABytes`, and `usleep`, plus atomics.

## Integration Points
Selected by `random/mod.rs` for VxWorks.

## Risks
Initialization can spin with sleeps until secure RNG readiness. Chunk advancement uses the requested len value after asserting success.

## Test and Build Signals
No local tests; VxWorks runtime tests validate readiness and byte generation.
