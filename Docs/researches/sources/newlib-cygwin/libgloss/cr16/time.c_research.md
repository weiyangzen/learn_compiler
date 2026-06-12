# Research: sources/newlib-cygwin/libgloss/cr16/time.c

## Purpose

`time.c` provides CR16 low-level time-related system hooks. It obtains wall-clock seconds from the simulator host service, implements `_time` and `_gettimeofday` in terms of that service, and reports `_times` as unsupported.

## Important APIs and Data Structures

- Exports `time_t _Time(time_t *timer)`, `time_t _time(time_t *tod)`, `clock_t _times(struct tms *buf)`, and `int _gettimeofday(struct timeval *tv, void *tzvp)`.
- Uses `HOST_SERVICE(SVC_TIME)` for host wall-clock time.
- Uses `struct timeval`, `struct timezone`, and `struct tms`.
- Sets `errno = EINVAL` for unsupported `_times`.

## Control Flow

`_Time` enters the host service layer and is expected to return a `time_t`. `_time` calls `_Time(NULL)`, stores the result through `tod` if non-null, and returns it. `_times` immediately fails with `EINVAL`. `_gettimeofday` zeroes timezone fields when supplied, fills microseconds with zero, fills seconds from `_time(0)`, and returns success.

## Dependencies

The file depends on CR16 host service definitions, newlib time and timeval headers, and a simulator implementation of `SVC_TIME`. It assumes `tv` is non-null in `_gettimeofday`.

## Integration Points

This source is part of `libsim.a` and supports libc `time`, `gettimeofday`, and time-dependent library code. It integrates with host-service syscall handling and with errno reporting for unsupported process CPU timing.

## Risks

`_Time` has no explicit return after `HOST_SERVICE`, so it relies on service/ABI behavior. `_gettimeofday` does not check for a null `tv`. Timezone data is always zeroed rather than host-derived. `_times` is a permanent error path, so code expecting process times will fail.

## Test and Build Signals

Signals include `_time` returning plausible nonnegative host time, `_gettimeofday` filling seconds and zero microseconds, `_times` returning `-1` with `errno == EINVAL`, and correct linking of time functions from `libsim.a`.
