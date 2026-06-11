# Research: sources/lttng-modules/src/probes/lttng-probe-jbd2.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-jbd2.c`
JBD2 probe module. Standard tracepoint wrapper for ext4 journal events.

Dependencies and integration:
Built when `CONFIG_JBD2` is enabled and uses `wrapper/tracepoint.h`.

Risks/study notes:
Like other simple probes, maintenance burden sits in matching instrumentation headers.
