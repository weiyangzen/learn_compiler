# Research: sources/lttng-modules/src/probes/lttng-probe-workqueue.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-workqueue.c`
Workqueue tracepoint probe wrapper.

Dependencies and integration:
Always built under `CONFIG_LTTNG`. Forward-declares workqueue internal structs before including `trace/events/workqueue.h`.

Risks/study notes:
Forward declarations exist because trace event prototypes may mention opaque workqueue internals.
