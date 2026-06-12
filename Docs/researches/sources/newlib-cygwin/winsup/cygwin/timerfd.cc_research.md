# Research: sources/newlib-cygwin/winsup/cygwin/timerfd.cc

## Purpose
This file implements Cygwin's `timerfd_tracker` runtime support. It maps Linux-style timerfd behavior onto NT timers, events, shared memory, a helper cygthread, and a hidden Windows message window used to detect realtime clock changes for `TFD_TIMER_CANCEL_ON_SET`.

## Important APIs/data structures
- Main methods include `timerfd_tracker::create`, `dtor`, `fixup_after_fork_exec`, `wait`, `gettime`, `settime`, `arm_timer`, `ioctl_set_ticks`, and the helper-thread `thread_func`.
- Shared state lives in a mapped section (`tfd_shared_hdl`/`tfd_shared`) with fields accessed through methods such as `set_clockid`, `set_exp_ts`, `set_interval`, `expiration_count`, `time_spec`, and instance counters.
- Synchronization/notification objects include `_access_mtx`, `_arm_evt`, `_disarm_evt`, `_timer`, `_expired_evt`, per-process `cancel_evt`, and `sync_thr`.
- `TFD_CANCEL_FLAGS` combines `TFD_TIMER_ABSTIME` and `TFD_TIMER_CANCEL_ON_SET`.

## Control flow
- `create` validates the clock, creates inheritable NT section/mutant/event/timer objects, creates process-local cancel/sync events, maps the shared section, initializes the clock ID and owner process ID, then starts `timerfd_thread`.
- The helper thread creates a hidden window, waits for the timer to be armed, then waits for the NT timer, disarm event, cancel event, or posted window messages. It updates expiration counts, handles one-shot versus interval timers, reprograms long intervals as needed, signals the timerfd event, and exits through the cygthread auto-release path on cancellation.
- `handle_timechange_window` consumes posted messages and, for realtime absolute cancel-on-set timers, turns `WM_TIMECHANGE` into a `-1` expiration count, disarms the timer, signals expiration, and remembers the message timestamp so each change is handled once.
- `settime` validates `itimerspec`, optionally returns the previous time, disarms if the new value is zero, otherwise calls `arm_timer`. `arm_timer` converts input times to 100 ns units, handles absolute versus relative semantics, stores interval and expiry state, resets pending expiration count, and calls `NtSetTimer`.
- `wait` blocks on the timerfd handle plus signal arrival, reads and resets the expiration count, maps `-1` to `ECANCELED`, zero to `EAGAIN` or retry, and saturates negative overflow to `INT64_MAX`.
- Fork/exec fixup remaps the inherited section, recreates process-local events, updates the owning Windows PID, and starts a new helper thread once per process.

## Dependencies
- Uses Cygwin headers for path/fhandler/dtable/cygheap/pinfo/error handling plus `timerfd.h`.
- Uses NT APIs such as `NtCreateSection`, `NtMapViewOfSection`, `NtCreateMutant`, `NtCreateEvent`, `NtCreateTimer`, `NtSetTimer`, `NtClose`, and `NtUnmapViewOfSection`.
- Uses Win32 message/window APIs (`RegisterClassW`, `CreateWindowExW`, `PeekMessageW`, `DispatchMessageW`, `DestroyWindow`) and wait APIs.
- Integrates clock conversion through `get_clock`, `get_clock_now`, clock IDs such as `CLOCK_REALTIME`, `CLOCK_BOOTTIME_ALARM`, and constants such as `NS100PERSEC`, `NSPERSEC`, and `FACTOR`.

## Integration points
- The fhandler timerfd layer calls this tracker to create shared timer state, arm/disarm, read waits, report current timer values, and preserve descriptors across fork/exec.
- Signal interruption is integrated through `wait_signal_arrived` and `_my_tls.call_signal_handler`.
- The hidden window is an integration workaround for Windows time-change broadcasts that would otherwise not reach a console/process without a window.

## Risks
- Message-window lifecycle and `WM_TIMECHANGE` handling are process-local but timer state is inherited; missed fixup or duplicate helper threads can produce stale cancel events or duplicate expiration handling.
- `settime` currently assigns `ret = 0` after `arm_timer`/`disarm_timer`, which makes this code worth reviewing carefully if error propagation changes are expected.
- Time arithmetic rounds nanoseconds to 100 ns units and converts long intervals to periodic or one-shot NT timers; overflow and off-by-one errors would affect expiration counts.
- The helper thread uses nested infinite waits and critical sections; cancellation/disarm races can lead to leaked waits or missed events if object state is changed without the mutex.
- Windows-specific strace/debug timing workaround in `create_timechange_window` signals a historically fragile path.

## Test/build signals
- Build should validate C++ designated initializer support used for `LARGE_INTEGER` and availability of NT timer/window definitions.
- Runtime tests should exercise one-shot, periodic, absolute, relative, nonblocking read, signal interruption, `TFD_TIMER_CANCEL_ON_SET`, disarm, long intervals beyond NT period limits, fork/exec descriptor inheritance, and alarm clock IDs.
