# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Descriptor1.0.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Descriptor1.0.yaml`
Purpose: round-trip test for a root-signature v1.0 part containing one root descriptor parameter. Important fields are `Version: 1`, a single `CBV` parameter with `ShaderVisibility: Domain`, `ShaderRegister: 31`, `RegisterSpace: 32`, and root flags enabling input assembler layout while denying geometry-root access. Study note: version 1.0 descriptors do not carry the v1.1 descriptor flag bits.
