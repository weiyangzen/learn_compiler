# Research: sources/perfetto/src/traced/probes/filesystem/range_tree.cc

Source group: `group-007546-cfafac1dc6e8`
Grouped report: `Docs/researches/groups/group-007546-cfafac1dc6e8_research.md`

## `sources/perfetto/src/traced/probes/filesystem/range_tree.cc`
Implements a compact range map from inode numbers to small sets of likely directory prefixes. `Insert()` assumes strictly increasing inode order and either extends the latest range’s `SmallSet` or starts a new range; `Get()` uses `upper_bound` then returns stringified prefixes from the preceding bucket. Risk is hidden precondition: `Get()` dereferences `lower->second` even when `map_` is empty, so callers must not query an empty tree.
