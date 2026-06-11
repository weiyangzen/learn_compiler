# Research: sources/perfetto/src/traced/probes/filesystem/range_tree_unittest.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/range_tree_unittest.cc`
Tests prefix-retention behavior with `kSetSize == 3`, verifying exact hits survive and older candidates fall out once the bounded set overflows. The test explicitly asserts the constant value, so changing `kSetSize` requires updating test expectations. Risk gap: no empty-tree or out-of-range query coverage.
