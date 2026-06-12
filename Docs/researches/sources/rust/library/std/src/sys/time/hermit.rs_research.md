# Research: sources/rust/library/std/src/sys/time/hermit.rs

## Purpose
This file implements `Instant` and `SystemTime` for the Hermit target using Hermit ABI `clock_gettime`.

## Important APIs/Data Structures
`clock_gettime(clock)` converts a Hermit `timespec` into PAL `Timespec`. `Instant(Timespec)` uses `CLOCK_MONOTONIC`. `SystemTime(Timespec)` uses `CLOCK_REALTIME`, exposes `MAX`, `MIN`, `new`, `now`, arithmetic helpers, and `UNIX_EPOCH`.

## Control Flow
`Instant::now()` and `SystemTime::now()` call the shared wrapper with different clock ids. Arithmetic delegates to `Timespec` checked add/sub and `sub_timespec`.

## Dependencies
It depends on `hermit_abi`, `crate::sys::cvt`, `crate::sys::pal::time::Timespec`, `crate::io`, and `crate::time::Duration`.

## Integration Points
`sys/time/mod.rs` selects this backend for `target_os = "hermit"` and re-exports its public time types to higher-level `std::time`.

## Risks
Correctness depends on Hermit clock ids and `Timespec::new` validation. `clock_gettime` errors are unwrapped, so platform failure panics.

## Test/Build Signals
There are no direct tests here. Signals come from Hermit target builds and std time tests that exercise `Instant::now`, `SystemTime::now`, and checked arithmetic.
