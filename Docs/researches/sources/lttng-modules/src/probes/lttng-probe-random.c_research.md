# Research: sources/lttng-modules/src/probes/lttng-probe-random.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-random.c`
Random subsystem tracepoint probe wrapper.

Dependencies and integration:
Only built if `include/trace/events/random.h` exists; `Kbuild` notes the tracepoint existed only from kernel 3.6 to 5.18.

Risks/study notes:
Availability is kernel-version dependent even before LTTng compatibility logic.
