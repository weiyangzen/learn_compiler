# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-ILDB.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-ILDB.yaml`
Purpose: round-trip test for the oldest visible PSV runtime-info schema paired with an `ILDB` program part. Important fields are `Version: 0`, `ShaderStage: 5`, `ResourceStride: 16`, and two resources, one valid `Sampler` and one intentionally `Invalid`. Study note: this shows that PSV decoding is allowed without a `DXIL` part and that unknown/invalid resource kinds are preserved.
