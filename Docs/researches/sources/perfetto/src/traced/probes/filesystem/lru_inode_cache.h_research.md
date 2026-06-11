# Research: sources/perfetto/src/traced/probes/filesystem/lru_inode_cache.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/lru_inode_cache.h`
Declares the inode cache with `std::map` for lookups and `std::list` for recency ordering. Important type alias is `InodeKey = std::pair<BlockDeviceID, Inode>`. Integration role is a best-effort accelerator for repeated inode-to-path resolution across trace reads.
