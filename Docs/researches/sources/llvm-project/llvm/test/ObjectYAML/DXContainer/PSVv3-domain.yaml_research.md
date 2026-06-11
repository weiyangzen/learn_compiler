# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-domain.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv3-domain.yaml`
Purpose: PSV v3 domain-shader coverage. Important fields are domain-stage metadata plus `EntryName: DSEntry`, empty `PatchOutputMap`, and string-table emission. Study note: the combination of stage-specific fields and shared string-table logic is the key integration point.
