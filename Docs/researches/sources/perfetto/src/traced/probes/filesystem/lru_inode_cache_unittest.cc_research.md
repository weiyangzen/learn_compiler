# Research: sources/perfetto/src/traced/probes/filesystem/lru_inode_cache_unittest.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/lru_inode_cache_unittest.cc`
Covers basic insertion/update and capacity eviction semantics using simple synthetic keys and `InodeMapValue` instances. The overflow test confirms LRU ordering is affected by `Get()`, not just `Insert()`. Risk gap: no duplicate-path merge behavior is tested because cache entries are treated as opaque values.
