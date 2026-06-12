# Research: sources/rust/src/tools/miri/src/shims/time.rs

## Purpose
This file implements time-related Unix, Windows, and macOS shims. It supplies wall-clock queries, monotonic clock queries, local time conversion, platform timebase functions, and sleep operations.

## Important APIs/Data Structures
`system_time_to_duration` converts `SystemTime` to Unix-epoch duration. `EvalContextExt` provides `parse_clockid`, `clock_gettime`, `gettimeofday`, `localtime_r`, Windows `GetSystemTimeAsFileTime`, `QueryPerformanceCounter`, `QueryPerformanceFrequency`, macOS `mach_absolute_time`, `mach_timebase_info`, `mach_wait_until`, Unix `nanosleep`, `clock_nanosleep`, and Windows `Sleep`.

## Control Flow
Real-time calls check isolation before using `SystemTime::now`. Monotonic calls use `machine.monotonic_clock`. Sleep functions compute deadlines and block the active thread with a callback that expects timeout unblocking. `localtime_r` reads `TZ` from Miri environment storage, converts UTC to a `chrono_tz` timezone, writes `tm` fields, and optionally writes timezone pointer and GMT offset fields.

## Dependencies
The module depends on `chrono`, `chrono_tz`, standard time APIs, target OS metadata, libc/windows layout lookup, environment helpers, last-error helpers, and Miri scheduler blocking APIs.

## Integration Points
Platform foreign-item dispatchers route clock, time, and sleep symbols here. Environment shims provide `TZ`. The scheduler consumes `BlockReason::Sleep` deadlines.

## Risks
Wall-clock operations are nondeterministic and rejected in isolation. `localtime_r` approximates DST with `tm_isdst = -1` and may not match libc exactly. Clock support is deliberately minimal. Very long runtimes can overflow supported counter widths.

## Test/Build Signals
Tests should cover realtime isolation rejection, monotonic clock behavior, invalid clock IDs, invalid timespecs, `gettimeofday` timezone pointer rejection, `TZ` conversion, Windows filetime/QPC values, macOS timebase, and sleep wakeup scheduling.
