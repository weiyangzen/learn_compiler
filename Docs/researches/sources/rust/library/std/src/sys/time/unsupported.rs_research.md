# Research: sources/rust/library/std/src/sys/time/unsupported.rs

## Purpose
This file provides fallback time types for targets without implemented time support. It preserves the backend API shape while making `now()` panic.

## Important APIs/Data Structures
`Instant(Duration)` and `SystemTime(Duration)` wrap durations. `UNIX_EPOCH` is zero. `SystemTime::MAX` and `MIN` are `Duration::MAX` and zero.

## Control Flow
`Instant::now()` and `SystemTime::now()` panic with a platform-not-implemented message. Arithmetic methods operate on the wrapped durations with checked add/sub and ordered subtraction.

## Dependencies
It depends only on `crate::time::Duration`.

## Integration Points
`sys/time/mod.rs` uses this as the catch-all backend and also combines it with Vexos for unsupported `SystemTime`.

## Risks
Any higher-level API that reaches `now()` on unsupported targets will panic. Arithmetic can still be used for values constructed internally, but there is no public wall-clock source here.

## Test/Build Signals
Unsupported target builds validate API compatibility. Tests should avoid calling `now()` unless they expect a panic.
