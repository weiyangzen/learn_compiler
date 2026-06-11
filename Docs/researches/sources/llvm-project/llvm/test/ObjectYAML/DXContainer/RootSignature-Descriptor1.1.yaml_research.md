# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Descriptor1.1.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Descriptor1.1.yaml`
Purpose: v1.1 root-signature counterpart to the prior test. Important fields are `Version: 2` and the same single `CBV` parameter augmented with `DATA_STATIC_WHILE_SET_AT_EXECUTE: true`; integration is pure `yaml2obj`/`obj2yaml` round-trip. Study note: this isolates the schema delta between root-signature versions 1.0 and 1.1.
