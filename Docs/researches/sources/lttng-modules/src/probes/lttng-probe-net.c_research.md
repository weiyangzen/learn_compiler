# Research: sources/lttng-modules/src/probes/lttng-probe-net.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-net.c`
Generic networking tracepoint probe wrapper.

Dependencies and integration:
Built under `CONFIG_NET`; maps kernel `trace/events/net.h` to LTTng instrumentation.

Risks/study notes:
No custom runtime path.
