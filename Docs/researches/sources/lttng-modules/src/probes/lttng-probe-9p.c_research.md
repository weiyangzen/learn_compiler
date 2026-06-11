# Research: sources/lttng-modules/src/probes/lttng-probe-9p.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-9p.c`
Thin module that binds LTTng instrumentation definitions for 9p kernel tracepoints. It includes kernel `<trace/events/9p.h>` first to validate macro compatibility, then instantiates LTTng tracepoints from `instrumentation/events/9p.h`.

Dependencies and integration:
Depends on `CONFIG_NET_9P` selection from `Kbuild`, kernel 9p headers, and LTTng tracepoint generation macros.

Risks/study notes:
No custom logic; compatibility lives in the instrumentation header and the kernel trace event layout.
