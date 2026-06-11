# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv2-amplification.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv2-amplification.yaml`
Purpose: PSV version 2 amplification-shader coverage, adding thread-group dimensions and richer resource entries. Important fields are `NumThreadsX/Y/Z`, `ResourceStride: 24`, resource `Kind` and `Flags.UsedByAtomic64`, plus the same vector metadata as v1. Study note: v2 is where resource descriptors become semantically richer; watch the jump in `RuntimeInfoSize` to 48.
