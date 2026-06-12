# Research: sources/rust/library/std/src/time.rs

## Purpose
This file exposes `std::time`'s public facade. It re-exports `core::time::Duration` and `TryFromFloatSecsError`, wraps platform-specific `crate::sys::time` clocks in stable `Instant` and `SystemTime` types, and documents the semantic split between monotonic elapsed-time measurement and wall-clock timestamps.

## Important APIs/Data Structures
The central structs are `Instant(time::Instant)`, `SystemTime(time::SystemTime)`, and `SystemTimeError(Duration)`. `Instant` provides `now`, `duration_since`, `checked_duration_since`, `saturating_duration_since`, `elapsed`, `checked_add`, and `checked_sub`. `SystemTime` provides `UNIX_EPOCH`, unstable `MAX` and `MIN`, `now`, `duration_since`, `elapsed`, checked arithmetic, and unstable saturating arithmetic. Trait implementations cover `Add`, `Sub`, `AddAssign`, `SubAssign`, `Debug`, `Display`, `Error`, `FromInner`, and `IntoInner`.

## Control Flow
Public methods delegate almost entirely to the inner sys type. `Instant::duration_since` is implemented as `checked_duration_since(...).unwrap_or_default()`, so reversed or non-monotonic instants saturate to zero. `Instant::elapsed` computes `Instant::now() - *self`. `SystemTime::duration_since` calls `sub_time` and maps the error duration into `SystemTimeError`; `elapsed` compares against `SystemTime::now()`. Infallible arithmetic operators call checked methods and panic on overflow.

## Dependencies
The file depends on `crate::sys::time` for all clock representation and clock reads, `core::time` for `Duration`, `crate::ops` arithmetic traits, `crate::fmt`, and `crate::error::Error`. The docs name target-specific syscalls such as `clock_gettime`, Windows file-time APIs, WASI clocks, and SGX usercalls, but those are implementation details behind `crate::sys`.

## Integration Points
`std::thread::sleep` examples and platform `sleep_until` implementations consume `Instant`; `SystemTime` integrates with filesystem/process wall-clock timestamps and external protocols through `UNIX_EPOCH`. `FromInner` and `IntoInner` connect the stable wrapper to sys-level internals without exposing those internals publicly.

## Risks
The main risks are platform clock differences, clock precision, representable range limits, and monotonicity bugs from hardware, virtualization, or OS behavior. `Instant` intentionally hides absolute values, and its current saturating subtraction may mask swapped-argument bugs. `SystemTime` is not monotonic, so callers must handle `Err(SystemTimeError)`. Arithmetic can panic when the sys representation overflows.

## Test/Build Signals
Stability attributes and rustdoc examples are important build signals. Correct behavior depends on platform-specific `crate::sys::time` tests and downstream tests of time arithmetic, panic behavior, and formatting. Feature-gated APIs (`time_systemtime_limits`, `time_saturating_systemtime`) require nightly feature coverage.
