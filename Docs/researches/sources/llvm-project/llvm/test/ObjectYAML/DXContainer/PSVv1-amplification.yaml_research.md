# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv1-amplification.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/PSVv1-amplification.yaml`
Purpose: PSV version 1 amplification-shader round-trip, adding signature/vector metadata over v0. Important fields are `UsesViewID: 0`, `SigInputVectors: 0`, `SigOutputVectors: [8,16,32,64]`, `RuntimeInfoSize: 36` in the expected output, and empty signature element arrays. Study note: v1 introduces fixed signature metadata even for stages that do not use it.
