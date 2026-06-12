# Research: sources/newlib-cygwin/winsup/cygwin/posix_timer.cc

## Purpose

`posix_timer.cc` implements POSIX timers, interval timers, `alarm`, and `ualarm` for Cygwin. It wraps Windows NT timers and events in `timer_tracker` objects and translates expirations into signals or callback threads.

## Important APIs/Data Structures

The main data structure is `timer_tracker`, which stores a magic value, `clock_id`, NT timer and cancellation events, an SRW lock, the `sigevent`, requested `itimerspec`, 100ns interval and expiration timestamp values, and overrun counters.

Public APIs include `timer_create`, `timer_gettime`, `timer_settime`, `timer_getoverrun`, `timer_delete`, `setitimer`, `getitimer`, `alarm`, and `ualarm`. The global `itimer_tracker` backs `ITIMER_REAL`, `alarm`, and `ualarm`.

## Control Flow

`timer_create` validates the clock and heap-allocates a `timer_tracker`. `timer_settime` validates input timespecs, locks the tracker, optionally returns the old value, cancels any existing timer thread, lazily creates NT event/timer handles, converts relative or absolute `itimerspec` values into NT due times, stores absolute expiration state, sets periodic timing when possible, and starts a Cygwin helper thread.

The helper thread waits on the NT timer or cancel event. On expiration it computes missed intervals, updates the next expiration timestamp, restarts long-period one-shot timers when required, then dispatches either `SIGEV_SIGNAL` through `sig_send` or `SIGEV_THREAD` through `pthread_create`. Overrun state prevents queuing multiple simultaneous notifications and records missed expirations for `timer_getoverrun`.

`setitimer` and `getitimer` convert between `itimerval` microseconds and `itimerspec` nanoseconds using `itimer_tracker`. `alarm` and `ualarm` set one-shot or interval `ITIMER_REAL` timers and return the previous remaining duration.

## Dependencies

This file depends on `posix_timer.h`, Cygwin thread and signal infrastructure, clock helpers such as `get_clock`, `get_clock_now`, `valid_timespec`, constants for 100ns conversion, and NT APIs including `NtCreateTimer`, `NtSetTimer`, `NtCancelTimer`, `NtCreateEvent`, and `NtClose`. It also uses `pthread_create` for `SIGEV_THREAD`.

## Integration Points

Timer expiration integrates with Cygwin's signal subsystem via `sig_send` and with pthreads via detached callback threads. The `ITIMER_REAL` compatibility layer connects older Unix APIs to POSIX timer machinery. Alarm clocks with `_ALARM` clock IDs request Windows wake-timer behavior through the NT timer resume flag.

## Risks

Timer state is concurrency-sensitive: cancellation releases the SRW lock while waiting for the helper thread, and destructor paths must avoid use-after-free by canceling before closing handles. Absolute timers depend on clock-specific conversion, including realtime versus monotonic clocks and TAI leap-second adjustment.

Intervals longer than the NT periodic timer limit require manual rearming. Overrun accounting saturates at `DELAYTIMER_MAX`, so tests need to account for clamping. `setitimer` only supports `ITIMER_REAL`.

## Test/Build Signals

Tests should cover create/set/get/delete, disarming, old-value return, relative and absolute timers, periodic timers, overrun reporting, `SIGEV_SIGNAL`, `SIGEV_THREAD`, invalid clocks and timer IDs, `setitimer/getitimer`, `alarm`, and `ualarm`. Build coverage should compile with NT timer declarations, pthread support, and clock conversion constants.
