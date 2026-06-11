# Research: sources/lttng-modules/src/probes/lttng-probe-compaction.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-compaction.c`
Compaction probe module. Includes `trace/events/compaction.h` and, on newer kernels, private `mm/internal.h`.

Dependencies and integration:
Guarded by `CONFIG_COMPACTION` and header existence logic in `Kbuild`. Uses a private include for kernels >= 5.18.

Risks/study notes:
Another example where probe availability is constrained by internal MM headers.
