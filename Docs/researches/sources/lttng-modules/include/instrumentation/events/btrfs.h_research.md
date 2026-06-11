# Research: sources/lttng-modules/include/instrumentation/events/btrfs.h

Source group: `group-007296-d691c34559c4`
Grouped report: `Docs/researches/groups/group-007296-d691c34559c4_research.md`

## `sources/lttng-modules/include/instrumentation/events/btrfs.h`
- Purpose: LTTng tracepoint definitions for Btrfs transaction, inode, extent, ordered extent, writeback, allocation, delayed-ref, chunk, reservation, cluster, and extent-state activity.
- Important symbols/configuration: `TRACE_SYSTEM btrfs`, `BTRFS_UUID_SIZE`, `lttng_fs_info_fsid`, many `LTTNG_LINUX_VERSION_CODE` and distro-range branches, plus event classes such as `btrfs__inode`, `btrfs__ordered_extent`, `btrfs_delayed_tree_ref`, `btrfs_delayed_data_ref`, `btrfs__chunk`, and `btrfs__reserve_extent`.
- Dependencies/integration: Pulls kernel Btrfs internals from `fs/btrfs/*`, `linux/writeback.h`, and LTTng version helpers; the header mirrors upstream Btrfs trace ABI changes by switching prototypes, field names, struct types, and refcount accessors across kernel versions.
- Risks/study notes: This file is compatibility-heavy and ABI-sensitive; the main study target is version drift in function signatures and struct layouts, including `btrfs_block_group` vs `btrfs_block_group_cache`, `page` vs `folio`, `atomic_read` vs `refcount_read`, and a visible copy/paste risk in some older `TP_ARGS(...)` branches for delayed data refs.
