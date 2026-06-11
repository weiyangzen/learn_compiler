# Research: sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/InvalidSize.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/InvalidSize.yaml`
Purpose: negative test for yaml2obj rejecting a container `FileSize` smaller than the required header-plus-parts footprint. Important fields are `FileSize: 64`, `PartCount: 2`, and two fixed-size parts; risk is silent generation of structurally invalid containers.
