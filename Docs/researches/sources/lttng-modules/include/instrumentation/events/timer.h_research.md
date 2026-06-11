# Research: sources/lttng-modules/include/instrumentation/events/timer.h

Source group: `group-007297-2c226a9bd1d3`
Grouped report: `Docs/researches/groups/group-007297-2c226a9bd1d3_research.md`

## `sources/lttng-modules/include/instrumentation/events/timer.h`
- Purpose: traces classic timers, hrtimers, and interval timers with extensive kernel-version compatibility.
- Important symbols: enum `hrtimer_mode`; helper macro `lttng_ktime_get_tv64`; event class `timer_class`; timer events `timer_start`, `timer_expire_entry`, `timer_expire_exit`, `timer_cancel`; mapped hrtimer events `timer_hrtimer_init`, `timer_hrtimer_start`, `timer_hrtimer_expire_entry`, `timer_hrtimer_expire_exit`, `timer_hrtimer_cancel`; mapped itimer events `timer_itimer_state`, `timer_itimer_expire`.
- Version/config logic: timer start/expire signatures change in `6.8+` and `5.2+`; hrtimer start prototype changes in `4.16+`; itimer payload types change at `4.11+` and `5.5+`.
- Dependencies: `linux/hrtimer.h`, `linux/timer.h`, `jiffies`, `HZ`, `pid_nr`, `hrtimer_get_expires`, `hrtimer_get_softexpires`.
- Integration role: provides latency/runtime observability across three timer subsystems while preserving function pointers and expiry timestamps.
- Risks/study notes: comments note timer pointer lifetime hazards after callback return; some events intentionally avoid dereferencing potentially stale timer objects.
