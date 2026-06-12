# Research: sources/rust/library/std/src/sys/time/solid.rs

## Purpose
This file implements `Instant` and `SystemTime` for SOLID/ASP3. Monotonic instants use ITRON system time ticks, while wall-clock time comes from SOLID RTC APIs.

## Important APIs/Data Structures
`Instant(itron::abi::SYSTIM)` represents microsecond ticks. `SystemTime(abi::time_t)` represents seconds from Unix epoch. Public constants include `UNIX_EPOCH`, `MAX`, and `MIN`; `SystemTime::from_time_t` is also exposed.

## Control Flow
`Instant::now()` calls `itron::time::get_tim()`. Duration arithmetic converts to or from microseconds. `SystemTime::now()` reads RTC data, converts it through `libc::mktime`, and wraps the resulting `time_t`. Wall-clock subtraction uses unsigned wrapping differences after comparing order.

## Dependencies
It depends on `MaybeUninit`, SOLID PAL `abi` and `itron`, `expect_success`, `libc::mktime`, pointer helpers, and `Duration`.

## Integration Points
`sys/time/mod.rs` selects this for `target_os = "solid_asp3"`. SOLID thread-local guard code is separate but shares the same PAL/ITRON platform layer.

## Risks
`mktime` is asserted not to fail and timezone/DST fields are manually populated. Instant conversions can fail if durations exceed `SYSTIM` range. Wall-clock precision is seconds only.

## Test/Build Signals
No local tests exist. SOLID target builds and std time tests provide coverage for now/arithmetic behavior.
