# Research: sources/lttng-modules/src/probes/lttng-probe-block.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-block.c`
Block-layer tracepoint probe module. It validates against kernel `trace/events/block.h` and emits LTTng equivalents.

Dependencies and integration:
Requires block tracing support (`CONFIG_BLOCK` and `CONFIG_EVENT_TRACING` from `Kbuild`), plus `wrapper/tracepoint.h` and block trace APIs.

Risks/study notes:
Still mostly declarative; block tracepoint schema changes are the key maintenance axis.
