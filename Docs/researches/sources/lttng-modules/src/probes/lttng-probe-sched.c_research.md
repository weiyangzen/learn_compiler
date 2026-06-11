# Research: sources/lttng-modules/src/probes/lttng-probe-sched.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-sched.c`
Scheduler tracepoint probe wrapper.

Dependencies and integration:
Always built under `CONFIG_LTTNG`; includes `wrapper/tracepoint.h`.

Risks/study notes:
Scheduler instrumentation is usually high-volume; runtime performance concerns live in generated event paths, not here.
