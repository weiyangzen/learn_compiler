# Research: sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ILDNPart.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ILDNPart.yaml`
Purpose: full DXContainer regression combining a parsed `ILDN` debug-name part with a parsed `DXIL` program part. Important fields are the eight-part header layout plus `DebugName` and `Program`; risk is interaction bugs between adjacent typed parts and offset propagation.
