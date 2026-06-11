# Research: sources/perfetto/src/traced/probes/filesystem/range_tree.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/range_tree.h`
Declares `RangeTree` as a map from inode lower bounds to `SmallSet<PrefixFinder::Node*, kSetSize>`, with `kSetSize = 3` in an anonymous namespace. The compression idea is that nearby inode numbers often share directory locality, so keeping a bounded candidate set reduces memory versus exact per-inode mappings. Study note: this header includes `inode_file_data_source.h` only for `Inode` typing, creating a relatively heavy dependency edge.
