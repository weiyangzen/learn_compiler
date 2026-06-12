# Research: sources/rust/library/std/src/sys/time/vexos.rs

## Purpose
This file implements monotonic `Instant` for Vexos using the VEX SDK high-resolution timer. Wall-clock `SystemTime` is intentionally provided by the unsupported backend in `mod.rs`.

## Important APIs/Data Structures
`Instant(Duration)` wraps elapsed microseconds as a `Duration`. It exposes `now`, `checked_sub_instant`, `checked_add_duration`, and `checked_sub_duration`.

## Control Flow
`Instant::now()` calls unsafe `vex_sdk::vexSystemHighResTimeGet()` and converts the returned microseconds to `Duration`. All arithmetic delegates to checked `Duration` operations.

## Dependencies
It depends on `vex_sdk` and `crate::time::Duration`.

## Integration Points
`sys/time/mod.rs` selects `vexos::Instant` for `target_os = "vexos"` and pairs it with `unsupported::SystemTime`.

## Risks
Timer resolution and monotonicity are delegated to the VEX SDK. The unsafe call must remain valid for the target environment. Lack of wall-clock support means APIs needing `SystemTime::now()` panic.

## Test/Build Signals
Vexos builds validate linkage to the SDK. Runtime time tests should focus on `Instant` arithmetic and avoid wall-clock `now()`.
