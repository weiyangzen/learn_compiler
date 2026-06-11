# Research: sources/lttng-tools/src/bin/lttng-sessiond/timer.cpp

Source group: `group-007322-45801937d585`
Grouped report: `Docs/researches/groups/group-007322-45801937d585_research.md`

## `sources/lttng-tools/src/bin/lttng-sessiond/timer.cpp`
Implements POSIX timer management for rotation-related session timers plus a dedicated signal-handling thread. Important symbols are RT signal numbers, `timer_signal_thread_qs()`, `timer_start/stop()`, session rotation start/stop helpers, `timer_signal_init()`, `thread_timer()`, and `launch_timer_thread()`; dependencies include `timer_create/settime/delete`, `sigwaitinfo`, health/RCU hooks, and rotation-thread job enqueueing. Integration role: converts timer expirations into serialized jobs for the rotation thread while carefully synchronizing timer teardown with signal delivery. Risks/study notes: teardown correctness depends on the `qs_done` handshake and pending-signal draining; one-shot pending-rotation timers deliberately avoid explicit disable paths to dodge deadlocks.
