# Research: sources/rust/library/std/src/sys/time/xous.rs

## Purpose
This file implements Xous `Instant` and `SystemTime` by querying OS services through blocking scalar messages.

## Important APIs/Data Structures
`Instant(Duration)` wraps elapsed milliseconds from the ticktimer service. `SystemTime(Duration)` wraps UTC milliseconds from the systime service. `UNIX_EPOCH` is zero duration.

## Control Flow
`Instant::now()` sends `ElapsedMs` to the ticktimer server and combines lower and upper scalar return words into a 64-bit millisecond count. `SystemTime::now()` does the same with `GetUtcTimeMs` from the systime server. Arithmetic delegates to `Duration`.

## Dependencies
It depends on `crate::os::xous::ffi::blocking_scalar`, Xous service identifiers and scalar enums, and `Duration`.

## Integration Points
`sys/time/mod.rs` selects this for `target_os = "xous"`. The implementation fits the uniform backend API consumed by `std::time`.

## Risks
Both `now()` functions panic on service request failure via `expect`. Precision is milliseconds. Correct 64-bit assembly depends on scalar word ordering.

## Test/Build Signals
Xous runtime tests should validate that ticktimer and systime services respond and that arithmetic behaves around multiword rollover boundaries.
