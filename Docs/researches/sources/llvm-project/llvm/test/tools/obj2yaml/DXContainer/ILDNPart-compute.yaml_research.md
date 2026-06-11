# Research: sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ILDNPart-compute.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ILDNPart-compute.yaml`
Purpose: minimal `ILDN` synthesis case where both `Flags` and `NameLength` are omitted and must be inferred. Important behavior is normalization to `Flags: 0` and `NameLength: 36`; this guards the defaulting path used by yaml2obj before obj2yaml re-emits canonical YAML.
