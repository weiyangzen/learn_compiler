# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/clock.h

## Purpose

`clock.h` declares Cygwin's internal clock abstractions, time conversion constants, clock-id encoding helpers, and timespec utilities.

## Important APIs/Data Structures

- Clock-id macros encode and decode process and thread CPU clock IDs.
- Time constants define Windows/Unix epoch offset and nanosecond, 100 ns, microsecond, and millisecond units.
- Abstract base class `clk_t` exposes `nsecs()`, `resolution()`, and convenience conversions.
- Derived classes represent realtime, TAI, process CPU, thread CPU, monotonic, coarse, and boottime clocks.
- Utility functions include `get_clock()`, `ts_diff()`, and `valid_timespec()`.

## Control Flow

Clock implementations override `now()` and optionally `resolution()` or initialization. The base class converts a `timespec` result into 100 ns, microsecond, or millisecond units. `ts_diff()` subtracts one timestamp from another with nanosecond borrow handling, and `valid_timespec()` checks nonnegative seconds and in-range nanoseconds.

## Dependencies

The header depends on Windows multimedia timing declarations from `<mmsystem.h>`, POSIX `clockid_t` and `timespec`, Windows integer types, and SRW locks for TAI leap-second state.

## Integration Points

Cygwin time syscalls, sleep/alarm code, strace timing, process/thread CPU clocks, and TAI support use these declarations. The process/thread clock-id macros define ABI-visible encoding.

## Risks

Clock-id encoding assumes `MAX_CLOCKS` is a power of two and that clock IDs remain compatible. Unit conversions can overflow if very large `timespec` values are accepted elsewhere. TAI leap-second state needs correct locking. `CLOCK_DELAY_MAX` shapes maximum sleep behavior and must align with Windows delay limits.

## Test/Build Signals

Tests should cover clock-id encode/decode round trips, process/thread clock detection, realtime and monotonic resolution, `ts_diff()` borrow cases, invalid timespec rejection, TAI leap-second access, coarse clock behavior, and maximum sleep/alarm delay boundaries.
