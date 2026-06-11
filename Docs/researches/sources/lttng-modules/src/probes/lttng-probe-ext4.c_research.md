# Research: sources/lttng-modules/src/probes/lttng-probe-ext4.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-ext4.c`
Ext4 probe module. Includes private ext4 headers (`ext4.h`, `mballoc.h`, `ext4_extents.h`) plus `trace/events/ext4.h`.

Dependencies and integration:
Built only when `CONFIG_EXT4_FS` and kernel source headers are available.

Risks/study notes:
Like Btrfs, tightly coupled to in-tree FS internals; any header movement can disable or break the probe.
