# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/posix_timer.h

Purpose: Declares the internal tracker for POSIX `timer_create`-style timers. It wraps Windows timer and synchronization objects while preserving POSIX clock, sigevent, interval, expiration, and overrun semantics.

Important APIs/data structures: `TT_MAGIC` marks valid `timer_tracker` instances. `timer_tracker` stores a magic value, `SRWLOCK`, POSIX `clockid_t`, `sigevent`, original `itimerspec`, Windows timer handle, cancel event, synchronization thread handle, interval/expiration timestamps in 100 ns units, current overrun count, and cumulative overrun count.

Control flow: Construction records clock/event configuration. `settime` arms or disarms the Windows timer and optionally returns old state. `gettime` reports current remaining/interval values. `thread_func` drives asynchronous notification. `cancel`, `arm_overrun_event`, and `disarm_overrun_event` manage cancellation and overrun accounting. `fixup_after_fork` resets timer state after process duplication.

Dependencies: Requires Windows `SRWLOCK`, `HANDLE`, `LONG64`, and POSIX `clockid_t`, `sigevent`, and `itimerspec`. It calls `get_clock(clock_id)->n100secs()`, so it depends on Cygwin clock abstractions being visible to implementation code.

Integration points: POSIX timer syscalls and signal/event notification code use this as the timer object. Fork handling must call the static fixup to avoid inherited Windows handles or stale threads.

Risks: Timer state is concurrent. Incorrect locking or cancellation can deliver extra events, lose expirations, or corrupt overrun counts. Forked children must not reuse parent timer threads/handles unsafely.

Test/build signals: Build requires clock and sigevent declarations. Runtime tests should cover one-shot and interval timers, `gettime`, disarm/rearm, overrun reporting, notification delivery, cancellation races, and fork behavior.
