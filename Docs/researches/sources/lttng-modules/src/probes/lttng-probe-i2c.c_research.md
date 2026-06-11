# Research: sources/lttng-modules/src/probes/lttng-probe-i2c.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-i2c.c`
I2C probe module with an extra policy knob.

Important symbols:
`extract_sensitive_payload` is a module parameter controlling whether possibly sensitive I2C buffer contents are extracted into events.

Dependencies and integration:
Includes kernel `trace/events/i2c.h`, then LTTng instrumentation. Built only if the kernel exposes the I2C trace events header.

Risks/study notes:
The module parameter signals privacy sensitivity at the instrumentation layer. Actual use depends on how `instrumentation/events/i2c.h` consults the flag.
