# Research: sources/newlib-cygwin/libgloss/moxie/qemu-time.c

## Purpose
This Moxie QEMU helper implements time-related routines using a memory-mapped MC146818-style RTC and stubs unsupported process timing.

## Important APIs/Data Structures
Important symbols: `_times`, `rtc_read`, `rtc_write`, `time`, `_gettimeofday`. Data structures/macros: `RTC_PORT`, `RTC_SECONDS`, `RTC_SECONDS_ALARM`, `RTC_MINUTES`, `RTC_MINUTES_ALARM`, `RTC_HOURS`, `RTC_HOURS_ALARM`, `RTC_DAY_OF_WEEK`, `RTC_DATE_OF_MONTH`, `RTC_MONTH`, `RTC_YEAR`, `RTC_CONFIG_A`, plus 6 more.

## Control Flow
`time` reads BCD RTC registers through `RTC_PORT`, converts them into `struct tm`, calls `mktime`, stores through `t` when non-null, and returns the epoch value; `_times` fails with `EINVAL`.

## Dependencies
It depends on QEMU RTC registers at `0x400`, `mktime`, `errno`, and `glue.h`.

## Integration Points
The Moxie make fragment places this object in `libsim.a`, `libqemu.a`, or both depending on whether the implementation is simulator-generic or QEMU-specific.

## Risks
The year/DST handling is marked uncertain and assumes the emulated RTC uses the expected BCD layout.

## Test/Build Signals
No standalone unit test is present in this file. Build validation should confirm that Moxie `Makefile.inc` places related objects in `libsim.a` or `libqemu.a`, and runtime validation should exercise the exported symbol under the matching simulator/monitor.
