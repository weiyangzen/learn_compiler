# Research: sources/perfetto/src/traced/probes/filesystem/fs_mount.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/fs_mount.h`
Declares `kMountsPath` and `ParseMounts()` with a default path of `/proc/mounts`. The exported type is a multimap because one block device can surface at multiple mountpoints. Study note: there is no caching here; consumers decide when to snapshot mounts.
