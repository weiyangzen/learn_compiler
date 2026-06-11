# Research: sources/lttng-modules/src/probes/lttng-probe-gpio.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-gpio.c`
GPIO tracepoint probe module. Pure wrapper around kernel GPIO events and LTTng instrumentation.

Dependencies and integration:
Built when `CONFIG_GPIOLIB` is enabled.

Risks/study notes:
No custom code path beyond module metadata.
