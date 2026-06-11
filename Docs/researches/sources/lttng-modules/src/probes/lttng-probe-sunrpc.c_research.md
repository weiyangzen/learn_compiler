# Research: sources/lttng-modules/src/probes/lttng-probe-sunrpc.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-sunrpc.c`
SUNRPC tracepoint probe wrapper.

Dependencies and integration:
Built when `CONFIG_SUNRPC` is enabled. Includes kernel `trace/events/sunrpc.h` but LTTng instrumentation file is named `rpc.h`, so local naming differs from kernel naming.

Risks/study notes:
The header-name mismatch is intentional and worth remembering when tracing build/include issues.
