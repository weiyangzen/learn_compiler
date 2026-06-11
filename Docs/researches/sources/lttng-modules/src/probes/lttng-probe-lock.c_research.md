# Research: sources/lttng-modules/src/probes/lttng-probe-lock.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-lock.c`
Lock tracepoint probe module.

Dependencies and integration:
Uses kernel `trace/events/lock.h` and LTTng instrumentation, but `Kbuild` currently disables building it with a comment saying the lock probe does not work.

Risks/study notes:
This file exists, but the build manifest intentionally omits it; that is the key integration fact.
