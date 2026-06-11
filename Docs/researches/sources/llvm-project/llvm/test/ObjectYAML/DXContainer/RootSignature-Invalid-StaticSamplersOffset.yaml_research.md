# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Invalid-StaticSamplersOffset.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Invalid-StaticSamplersOffset.yaml`
Purpose: negative test for computed static-sampler offset validation. Important config is a single SRV descriptor parameter but `StaticSamplersOffset: 0`, where the checker expects `48`. Study note: this guards internal size accounting for parameter payloads.
