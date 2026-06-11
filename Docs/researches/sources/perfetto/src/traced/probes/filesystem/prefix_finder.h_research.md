# Research: sources/perfetto/src/traced/probes/filesystem/prefix_finder.h

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/prefix_finder.h`
Defines `PrefixFinder` and nested `Node`, whose `ToString()` reconstructs slash-separated prefixes via parent links. Important details are `limit_`, trie children stored in an ordered `std::set<Node, NodeComparator>`, and debug-only `finalized_` enforcement. Study note: root prefix stringifies to `""`, so callers must interpret empty string as `/`.
