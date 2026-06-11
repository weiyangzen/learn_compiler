# Research: sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/DXILPart.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/DXILPart.yaml`
Purpose: validates DXContainer round-tripping with both `DXIL` and `ILDB` parts parsed as embedded program payloads. Important symbols/configuration are `Header` (`FileSize`, `PartCount`, `PartOffsets`) and per-part `Program` fields (`MajorVersion`, `ShaderKind`, `DXILMajorVersion`, `DXILSize`, `DXIL` bytes); dependencies are `yaml2obj`, `obj2yaml`, `FileCheck`, and `diff`, with risk around offset/size accounting and part-specific pretty-printing.
