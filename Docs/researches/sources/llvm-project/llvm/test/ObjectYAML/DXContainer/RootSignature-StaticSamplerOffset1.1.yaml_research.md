# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-StaticSamplerOffset1.1.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-StaticSamplerOffset1.1.yaml`
Purpose: validates static-sampler-offset computation for version 1.1 root parameter encodings. Important fields mirror the 1.0 case but use `Version: 2`, an `SRV` descriptor with `DATA_STATIC_WHILE_SET_AT_EXECUTE`, and a range with `DESCRIPTORS_STATIC_KEEPING_BUFFER_BOUNDS_CHECKS`; expected `StaticSamplersOffset` is `116`. Study note: this is the canonical example of the larger v1.1 descriptor and range payload sizes.
