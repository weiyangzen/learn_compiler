# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-vertex.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-vertex.yaml`
Purpose: PSV v3 vertex-shader coverage. Important fields are `EntryName: VSEntry`, resource flags including `UsedByAtomic64: true` on the intentionally `Invalid` resource, and the shared v3 string-table layout. Study note: the differing boolean on the second resource makes this file useful for flag round-trip coverage.
