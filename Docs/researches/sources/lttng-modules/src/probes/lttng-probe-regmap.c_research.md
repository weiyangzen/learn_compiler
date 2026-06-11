# Research: sources/lttng-modules/src/probes/lttng-probe-regmap.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-regmap.c`
Regmap tracepoint probe wrapper that includes a private kernel header from `drivers/base/regmap/trace.h` instead of a public `trace/events/*` path.

Dependencies and integration:
Built only when `CONFIG_REGMAP` and that private trace header exist. Undefines `TRACE_INCLUDE_PATH/FILE` before generating LTTng tracepoints.

Risks/study notes:
Another full-kernel-source dependency. Private include path changes will disable or break the probe.
