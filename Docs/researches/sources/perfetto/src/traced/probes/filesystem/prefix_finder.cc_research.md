# Research: sources/perfetto/src/traced/probes/filesystem/prefix_finder.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/prefix_finder.cc`
Builds a trie of “good enough” directory prefixes from DFS-ordered paths, selecting prefixes that bound later lookup work to a configurable step limit. It tracks the previously seen path in `state_`, flushes prefixes when sibling runs exceed the limit boundary, and after `Finalize()` allows `GetPrefix(path)` to walk the stored trie. Main risk is algorithmic precondition: correctness depends on `AddPath()` receiving paths in DFS order and no more inserts after finalization.
