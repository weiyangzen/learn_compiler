# Research: sources/rust/library/std/src/sys/time/unix.rs

## Purpose
This file implements Unix-family `Instant` and `SystemTime` using PAL `Timespec` and POSIX clocks.

## Important APIs/Data Structures
`SystemTime { t: Timespec }` represents realtime clock values and exposes `MAX`, `MIN`, `new`, `now`, subtraction, checked add/sub, and custom `Debug`. `Instant { t: Timespec }` uses `CLOCK_UPTIME_RAW` on Apple and `CLOCK_MONOTONIC` elsewhere, exposes arithmetic, `into_timespec`, Apple `into_mach_absolute_time_ceil`, `AsInner<Timespec>`, and custom `Debug`.

## Control Flow
`SystemTime::now()` reads `CLOCK_REALTIME`. `Instant::now()` reads the selected monotonic clock. Arithmetic delegates to `Timespec`. Apple conversion obtains `mach_timebase_info`, converts seconds/nanoseconds to absolute-time ticks, and rounds up.

## Dependencies
It depends on `crate::sys::pal::time::Timespec`, `crate::sys::AsInner`, `libc`, `Duration`, `fmt`, and `io`.

## Integration Points
`sys/time/mod.rs` selects this for Unix family, WASI, and TeeOS targets. Sleep-until PAL implementations can use `Instant::into_timespec` on supported Unix targets.

## Risks
Clock selection is platform-specific; Apple uses uptime rather than POSIX monotonic to align with kernel deadlines. Apple mach conversion has precision and representability constraints. `SystemTime::new` is unused on some targets but important for conversions.

## Test/Build Signals
Unix std time tests cover now/arithmetic/debug. Apple-specific deadline tests should exercise `into_mach_absolute_time_ceil`.
