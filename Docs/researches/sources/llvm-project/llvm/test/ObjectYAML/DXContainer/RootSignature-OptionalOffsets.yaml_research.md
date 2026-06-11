# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-OptionalOffsets.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-OptionalOffsets.yaml`
Purpose: verifies that omitted `RootParametersOffset` and `StaticSamplersOffset` are computed automatically for a mixed v1.1 root signature. Important fields are three parameters (constants, SRV descriptor, descriptor table), expected `RootParametersOffset: 24`, and expected `StaticSamplersOffset: 116` documented by the arithmetic comment. Study note: this is the reference for offset inference rules.
