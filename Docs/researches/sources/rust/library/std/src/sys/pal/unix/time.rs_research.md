# Research: sources/rust/library/std/src/sys/pal/unix/time.rs

## Purpose
This file provides Unix `timespec` utilities used by time, futex, and pthread timeout code, with Y2038-aware support on selected 32-bit GNU/Linux targets.

## Important APIs and Data Structures
`TIMESPEC_MAX` and QNX-only `TIMESPEC_MAX_CAPPED` provide maximum timeout constants. `Timespec` stores signed seconds and a validated `Nanoseconds` value. Methods include `new`, `zero`, `now`, `sub_timespec`, `checked_add_duration`, `checked_sub_duration`, `to_timespec`, QNX `to_timespec_capped`, and 32-bit GNU/Linux `to_timespec64`. `__timespec64` mirrors the C ABI for 64-bit time syscalls.

## Control Flow
`Timespec::new` normalizes Apple negative subsecond timestamps and rejects invalid nanoseconds. `now` tries weak `__clock_gettime64` on eligible 32-bit GNU/Linux systems before falling back to `clock_gettime`. Arithmetic helpers handle carry/borrow and overflow explicitly. Conversion to libc `timespec` fails if the fields do not fit target libc types.

## Dependencies
The file depends on `core::num::niche_types::Nanoseconds`, `crate::time::Duration`, `crate::io`, `libc`, and Unix weak linkage for optional time64 support.

## Integration Points
Unix futex waits and pthread condition-variable timeouts use `Timespec`. File time and system time code can also rely on its conversion helpers.

## Risks
Time arithmetic is sensitive to overflow, platform representation differences, and libc type widths. Apple normalization must remain consistent with round-trip expectations. Weak time64 detection matters for Y2038 behavior on 32-bit GNU/Linux.

## Test and Build Signals
No direct tests are present in this file. Broader time, sync, and futex tests provide indirect validation.
