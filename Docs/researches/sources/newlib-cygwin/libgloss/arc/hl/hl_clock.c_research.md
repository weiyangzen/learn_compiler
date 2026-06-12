# Research: sources/newlib-cygwin/libgloss/arc/hl/hl_clock.c

## Purpose

`hl_clock.c` implements clock and times support for ARC hostlink, combining host time with the local ARC timer when available.

## Important APIs and Data Structures

Important APIs are `_hl_clock`, `_clock`, and `_times`. It uses `_arc_timer_default_present`, `_arc_timer_default_read`, `_hl_message(HL_SYSCALL_CLOCK)`, and `CLOCKS_PER_SEC`.

## Control Flow

`_hl_clock` asks the host for a clock value and adds the local timer count when the default ARC timer is present. `_clock` returns that value. `_times` fills all CPU time fields with the same clock value and returns it.

## Dependencies

It depends on errno/time/times headers, `arc-timer.h`, `hl_toolchain.h`, and `hl_api.h`.

## Integration Points

This file supports libc `clock`, `times`, busy-wait sleep helpers, and profiling timestamps in hostlink builds.

## Risks

Timer units and host clock units must align well enough for callers. If no hostlink reply is available, timing quality degrades. `_times` does not distinguish user/system or child time.

## Test and Build Signals

Build signals are resolved `_clock` and `_times`. Runtime signals include advancing `clock()` and populated `struct tms` fields.
