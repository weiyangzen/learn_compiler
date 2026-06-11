# Research: sources/perfetto/src/traced/probes/filesystem/inode_file_data_source.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/inode_file_data_source.cc`
Implements the `linux.inode_file_map` data source that resolves inode/device pairs from ftrace metadata into trace `InodeFileMap` entries using a layered strategy: static map, LRU cache, then delayed batched filesystem scan. Constructor decodes `InodeFileConfig` fields (`scan_mount_points`, `mount_point_mapping`, `scan_interval_ms`, `scan_delay_ms`, `scan_batch_size`, `do_not_scan`); runtime flow groups requested inodes by block device, emits immediately found entries, and schedules `FileScanner` work for unresolved ones. Major risks are asynchronous state complexity and filtering semantics: `scan_mount_points_` logic skips a block device if any associated mountpoint is outside the allowlist, and unresolved inode sets are carried across scans through `missing_inodes_` / `next_missing_inodes_`.
