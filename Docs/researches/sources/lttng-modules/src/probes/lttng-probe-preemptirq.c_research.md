# Research: sources/lttng-modules/src/probes/lttng-probe-preemptirq.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-preemptirq.c`
Preempt/IRQ tracepoint probe wrapper.

Dependencies and integration:
Built only when `CONFIG_PREEMPTIRQ_EVENTS` is enabled. Includes `linux/uaccess.h`, implying instrumentation may reference user-copy helpers/macros.

Risks/study notes:
No custom logic in this file; relevant complexity is in the instrumentation header.
