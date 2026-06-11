# Research: sources/lttng-modules/src/probes/lttng-probe-vmscan.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-vmscan.c`
VMSCAN tracepoint probe wrapper.

Dependencies and integration:
Always built under `CONFIG_LTTNG`; includes kernel `trace/events/vmscan.h` but LTTng instrumentation file is `mm_vmscan.h`.

Risks/study notes:
Another naming mismatch between kernel header and LTTng instrumentation filename.
