# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Invalid-RootParameterOffset.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Invalid-RootParameterOffset.yaml`
Purpose: negative test for validating the required root-parameter offset. Important field is the deliberately wrong `RootParametersOffset: 36` in an otherwise header-only v1.1 root signature; `yaml2obj` must reject it with a precise error. Study note: layout offsets are treated as semantically checked, not merely advisory metadata.
