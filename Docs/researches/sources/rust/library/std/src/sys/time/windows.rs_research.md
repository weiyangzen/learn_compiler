# Research: sources/rust/library/std/src/sys/time/windows.rs

## Purpose
This file implements Windows `Instant` and `SystemTime`. `Instant` uses `QueryPerformanceCounter` through PAL helpers, and `SystemTime` uses Windows `FILETIME`.

## Important APIs/Data Structures
`Instant { t: Duration }` stores nanoseconds relative to an arbitrary shifted QPC epoch. `SystemTime { t: c::FILETIME }` stores 100ns intervals since 1601. `UNIX_EPOCH` is built from the Windows interval offset to 1970. `SystemTime` implements comparison, debug, hash, `From<FILETIME>`, and `IntoInner<FILETIME>`.

## Control Flow
`Instant::now()` reads QPC frequency and counter, converts to nanoseconds with `mul_div_u64`, then adds a large offset to reduce underflow for past calculations. `checked_sub_instant()` treats small negative deltas within `perf_counter::epsilon()` as zero. `SystemTime::now()` calls `GetSystemTimePreciseAsFileTime`; arithmetic converts between intervals and `Duration`.

## Dependencies
It depends on Windows PAL time helpers (`perf_counter`, `intervals2dur`, `checked_dur2intervals`, `INTERVALS_PER_SEC`), `crate::sys::c`, `mul_div_u64`, `Duration`, `fmt`, `mem`, and hashing/comparison traits.

## Integration Points
`sys/time/mod.rs` selects this for `target_os = "windows"`. Filesystem and OS APIs can convert to/from raw `FILETIME` through `IntoInner` and `From`.

## Risks
QPC measurement error is handled with an epsilon, but clock anomalies remain platform-sensitive. `SystemTime` cannot represent times before 1601, so checked subtraction rejects negative intervals. The artificial `Instant` offset must avoid overflow while reducing underflow.

## Test/Build Signals
Windows std time tests should cover QPC monotonic behavior, epsilon handling, `FILETIME` conversion, and checked arithmetic bounds.
