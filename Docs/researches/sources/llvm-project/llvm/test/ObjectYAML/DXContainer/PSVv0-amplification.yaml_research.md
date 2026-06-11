# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-amplification.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv0-amplification.yaml`
Purpose: PSV version 0 amplification-shader round-trip. Important fields are `ShaderStage: 14`, `PayloadSizeInBytes: 4092`, `ResourceStride: 16`, and the preserved resource list; integration is with a matching `DXIL.Program.ShaderKind: 14`. Study note: v0 carries only stage-specific runtime fields plus resource table, without later signature/vector metadata.
