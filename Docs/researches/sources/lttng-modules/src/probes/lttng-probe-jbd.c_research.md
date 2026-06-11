# Research: sources/lttng-modules/src/probes/lttng-probe-jbd.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-jbd.c`
JBD probe module. Standard tracepoint wrapper for ext3 journal events.

Dependencies and integration:
Built when `CONFIG_JBD` is enabled.

Risks/study notes:
No runtime logic in this file.
