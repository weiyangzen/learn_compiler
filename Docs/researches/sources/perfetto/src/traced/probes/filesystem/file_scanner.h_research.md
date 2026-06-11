# Research: sources/perfetto/src/traced/probes/filesystem/file_scanner.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/file_scanner.h`
Declares the traversal engine and delegate protocol: `OnInodeFound(BlockDeviceID, Inode, path, type)` plus `OnInodeScanDone()`. Important configuration is scan slicing through `scan_interval_ms_` and `scan_steps_`, with a `WeakPtrFactory` guarding asynchronous rescans. Study note: `BlockDeviceID` and `Inode` come from traced data-source types, so this helper is tailored to inode mapping, not generic file walking.
