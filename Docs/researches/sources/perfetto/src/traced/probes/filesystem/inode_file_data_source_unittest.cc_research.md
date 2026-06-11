# Research: sources/perfetto/src/traced/probes/filesystem/inode_file_data_source_unittest.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/inode_file_data_source_unittest.cc`
Tests the three resolution tiers: dynamic scan populates cache, static map lookup bypasses cache insertion, and direct cache hits emit without scanning. The test subclass overrides `FillInodeEntry` and seeds `mount_points_` manually from testdata `st_dev`, isolating behavior from live `/proc/mounts`. Risk gap: config features like `mount_point_mapping`, `scan_mount_points`, `do_not_scan`, and multi-scan rollover are not validated.
