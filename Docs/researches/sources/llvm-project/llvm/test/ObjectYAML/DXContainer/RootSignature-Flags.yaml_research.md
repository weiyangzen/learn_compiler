# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Flags.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-Flags.yaml`
Purpose: minimal root-signature flags round-trip with zero parameters and zero static samplers. Important fields are `Version: 2`, `RootParametersOffset: 24`, `StaticSamplersOffset: 24`, `Parameters: []`, and the two booleans `AllowInputAssemblerInputLayout` and `DenyGeometryShaderRootAccess`. Study note: this is the cleanest reference for header-only root-signature layout.
