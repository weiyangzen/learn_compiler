# Research: sources/lttng-modules/src/probes/lttng-probe-asoc.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-asoc.c`
ASoC probe module wrapper. Same pattern as other simple probes: include kernel `trace/events/asoc.h`, then instantiate matching LTTng tracepoints.

Dependencies and integration:
Built only when `CONFIG_SND_SOC` is enabled.

Risks/study notes:
Any ABI drift between kernel `trace/events/asoc.h` and LTTng’s `instrumentation/events/asoc.h` will surface at compile time.
