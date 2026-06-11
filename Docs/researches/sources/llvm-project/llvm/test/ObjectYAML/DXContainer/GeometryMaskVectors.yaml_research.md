# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/GeometryMaskVectors.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/GeometryMaskVectors.yaml`
Purpose: analogous mask-vector test for geometry shaders. Important config is `ShaderStage: 2`, `OutputStreamMask: 3`, `UsesViewID: 1`, `SigInputVectors: 3`, `SigOutputVectors: [1,1,0,0]`, plus stream-specific output elements and corresponding output/input maps. Study note: the interesting ABI detail is that separate output streams produce separate vector-mask rows.
