# Research: sources/perfetto/src/traced/probes/filesystem/prefix_finder_unittest.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/prefix_finder_unittest.cc`
Validates the documented example: with limit 4, `/a/*` collapses to root while `/b/*` gets `/b` as prefix. This is a behavior test of the prefix-selection heuristic rather than trie internals. Risk gap: no coverage for degenerate orders, repeated paths, or larger depth transitions.
