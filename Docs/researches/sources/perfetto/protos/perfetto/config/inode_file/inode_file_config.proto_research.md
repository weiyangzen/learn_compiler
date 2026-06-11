# Research: sources/perfetto/protos/perfetto/config/inode_file/inode_file_config.proto

Source group: `group-007471-1e0210acf307`
Grouped report: `Docs/researches/groups/group-007471-1e0210acf307_research.md`

## `sources/perfetto/protos/perfetto/config/inode_file/inode_file_config.proto`
Defines deprecated `InodeFileConfig` for inode-to-file mapping scans. Important fields cover scan cadence and batch sizing, `do_not_scan`, mount-point filters, and `MountPointMappingEntry` remapping from mount points to scan roots. Integration role is legacy file/inode enrichment. Main risk is explicit in the file: unmaintained, deprecated, and likely broken on modern systems.
