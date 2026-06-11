# Research: sources/lttng-modules/src/probes/lttng-probe-scsi.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-scsi.c`
SCSI tracepoint probe wrapper.

Dependencies and integration:
Built when `CONFIG_SCSI` is enabled. Includes `scsi/scsi_device.h` before kernel `trace/events/scsi.h`.

Risks/study notes:
No local runtime logic.
