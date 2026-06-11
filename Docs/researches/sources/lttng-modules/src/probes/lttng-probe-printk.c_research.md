# Research: sources/lttng-modules/src/probes/lttng-probe-printk.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-printk.c`
Printk tracepoint probe wrapper.

Dependencies and integration:
Always built under `CONFIG_LTTNG`. `Kbuild` relaxes frame-size warnings for this object, which hints that the generated tracepoint code can be stack-heavy.

Risks/study notes:
The custom frame warning threshold is the main nontrivial build characteristic.
