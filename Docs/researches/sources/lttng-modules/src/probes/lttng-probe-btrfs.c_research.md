# Research: sources/lttng-modules/src/probes/lttng-probe-btrfs.c

Source group: `group-007309-ade8bfdb22c1`
Grouped report: `Docs/researches/groups/group-007309-ade8bfdb22c1_research.md`

## `sources/lttng-modules/src/probes/lttng-probe-btrfs.c`
Btrfs probe module with direct inclusion of private Btrfs internal headers (`ctree.h`, `transaction.h`, `volumes.h`, optionally `block-group.h`) before kernel trace event validation.

Dependencies and integration:
Built only when `CONFIG_BTRFS_FS` and matching source headers exist. Uses relative includes into the kernel source tree, so it requires full sources, not just exported headers.

Risks/study notes:
Highly coupled to kernel internal Btrfs layout. Version guard for `block-group.h` shows concrete schema churn.
