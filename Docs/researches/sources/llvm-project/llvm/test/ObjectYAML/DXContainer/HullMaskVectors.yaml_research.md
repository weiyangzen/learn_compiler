# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/HullMaskVectors.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/HullMaskVectors.yaml`
Purpose: hull-shader PSV v2 mask-vector test with patch/primitive data and ViewID enabled. Important fields are `InputControlPointCount: 32`, `OutputControlPointCount: 16`, `SigPatchConstOrPrimVectors: 7`, `OutputVectorMasks: [0x4]`, `PatchOrPrimMasks: [0x800080]`, and `InputPatchMap`; integration is round-trip through ObjectYAML. Study note: this combines control-point IO with patch-constant masks, which is one of the denser PSV layouts.
