# Research: sources/lttng-modules/src/probes/lttng-probe-timer.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-timer.c`
Timer tracepoint probe wrapper.

Dependencies and integration:
Includes `linux/sched.h` before `trace/events/timer.h` and uses `wrapper/tracepoint.h`.

Risks/study notes:
No custom logic.
