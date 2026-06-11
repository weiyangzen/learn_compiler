# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/DomainMaskVectors.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/DomainMaskVectors.yaml`
Purpose: round-trip test for DXContainer PSV version 2 domain-shader vector-mask encodings with ViewID enabled. Important fields are `ShaderStage: 4`, `UsesViewID: 1`, `SigPatchConstOrPrimVectors: 7`, `SigInputVectors: 1`, `SigOutputVectors: [1,0,0,0]`, and the detailed `OutputVectorMasks`, `InputOutputMap`, and `PatchOutputMap`; integration is `yaml2obj | obj2yaml`. Study note: this is specifically about compact mask serialization, not DXIL bytecode.
