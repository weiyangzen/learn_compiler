# Research: sources/lttng-modules/src/probes/lttng-probe-rcu.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-rcu.c`
RCU tracepoint probe wrapper.

Dependencies and integration:
Includes `linux/rcupdate.h` plus kernel `trace/events/rcu.h`.

Risks/study notes:
No custom runtime logic.
