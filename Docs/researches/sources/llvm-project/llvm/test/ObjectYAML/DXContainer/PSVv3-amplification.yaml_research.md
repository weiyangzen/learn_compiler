# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-amplification.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-amplification.yaml`
Purpose: PSV version 3 amplification-shader coverage, adding an entry-name string table. Important fields are `EntryName: ASEntry`, `RuntimeInfoSize: 52`, and the expected emitted `StringTable` with offset 1, plus inherited v2 thread/resource fields. Study note: v3’s main ABI addition is indirection through the string table.
