# Research: sources/perfetto/src/traced/probes/filesystem/lru_inode_cache.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/lru_inode_cache.cc`
Implements a classic list+map LRU cache from `(BlockDeviceID, Inode)` to `InodeMapValue`. `Get()` promotes entries by reinserting the current key/value at the list front, and `Insert()` evicts the list tail when capacity is exceeded. Risk/study note: `Get()` returns a pointer into the list front after mutation, so callers must not retain it across further cache operations.
