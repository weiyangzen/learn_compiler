# Research: sources/lttng-modules/src/probes/lttng-probe-statedump.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-statedump.c`
Special statedump probe module. Unlike most probe wrappers, it does not validate against an existing kernel `trace/events/*` header; it directly instantiates LTTng-defined events from `instrumentation/events/lttng-statedump.h`.

Important symbols/configuration:
Defines `TP_SESSION_CHECK`, indicating event generation likely enforces session checks inside the tracepoint macros.

Dependencies and integration:
Uses a range of networking/scheduler headers because statedump events describe kernel state snapshots rather than mirror a kernel tracepoint provider.

Risks/study notes:
This is LTTng-owned instrumentation, not a kernel tracepoint mirror, so ABI/schema is controlled entirely by LTTng.
