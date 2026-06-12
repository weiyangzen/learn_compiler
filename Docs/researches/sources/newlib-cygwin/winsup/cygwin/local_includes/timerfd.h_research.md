# Research: sources/newlib-cygwin/winsup/cygwin/local_includes/timerfd.h

Purpose: Declares Cygwin's Linux-compatible `timerfd` implementation classes. It stores timer state in shared memory so duplicated or forked file descriptors see consistent expiration counts.

Important APIs/data structures: `timerfd_shared` holds clock id, original `itimerspec`, expiration timestamp, interval, expiration count, settime flags, and last time-change message timestamp. `timerfd_tracker` owns shared section/mutex/event/timer handles, process-local cancel and sync handles, mapped `timerfd_shared`, instance count, pid fixup marker, a hidden time-change window, and pseudoconsole-related timer notifications.

Control flow: `create` allocates shared state and Windows synchronization objects. `settime` enters the critical section, arms or disarms the NT timer, and updates shared timestamps/flags. The worker `thread_func` waits for arm/disarm/timer/cancel events, increments expiration counts, and signals the readable event. `wait` and read paths consume/reset counts. Fork/exec fixups remap handles and restart process-local support.

Dependencies: Includes `clock.h` and `ntdll.h`; uses POSIX `clockid_t`/`itimerspec`, Windows handles/events/mutexes/timers/windows messages, NT `NtCancelTimer`, and interlocked 64-bit operations.

Integration points: `timerfd_create`, `timerfd_settime`, `timerfd_gettime`, fd read/ioctl/select handling, fork/exec descriptor duplication, and time-change notification paths use this tracker.

Risks: Shared/process-local state split is subtle. Time-change cancellation flags must survive disarm as noted in the source. Instance counting controls thread lifetime. The header contains a suspicious `void timer_expired() const { timer_expired(); }` overload that would recurse if selected, so implementation usage must avoid that path or rely on overload resolution carefully.

Test/build signals: Runtime signals include one-shot/periodic expiration counts, read resets, nonblocking waits, disarm/rearm, duplicated fd shared counts, fork/exec fixups, `TFD_TIMER_CANCEL_ON_SET`, and select readiness through `get_timerfd_handle`.
