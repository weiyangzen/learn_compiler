# Research: sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ILDNPart-compute-length.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ILDNPart-compute-length.yaml`
Purpose: checks yaml2obj computes `NameLength` automatically for an `ILDN` part when only `Flags` and `DebugName` are given. Integration role is another normalization test: obj2yaml must dump the synthesized length, with risk around string-length calculation or terminator handling.
