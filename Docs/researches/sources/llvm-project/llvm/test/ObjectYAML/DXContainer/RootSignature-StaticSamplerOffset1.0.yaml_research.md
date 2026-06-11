# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-StaticSamplerOffset1.0.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-StaticSamplerOffset1.0.yaml`
Purpose: validates static-sampler-offset computation for version 1.0 root parameter encodings. Important fields are three parameters spanning constants, CBV descriptor, and descriptor table, with expected `StaticSamplersOffset: 108` and root flags enabled. Study note: compare directly with the v1.1 file to see the 20-byte versus 24-byte descriptor-range layout difference.
