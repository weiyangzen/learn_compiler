# Research: sources/lttng-modules/src/probes/lttng-probe-irq.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-irq.c`
IRQ tracepoint probe module. Standard wrapper plus `wrapper/tracepoint.h`.

Dependencies and integration:
Always built under `CONFIG_LTTNG`; depends on kernel IRQ trace events.

Risks/study notes:
No local logic; wrapper header suggests compatibility helpers may be needed for tracepoint macros.
