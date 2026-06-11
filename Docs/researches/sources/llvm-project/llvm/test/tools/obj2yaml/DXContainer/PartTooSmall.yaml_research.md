# Research: sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/PartTooSmall.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/PartTooSmall.yaml`
Purpose: negative parse test showing obj2yaml falls over to a bounds error when a typed part (`HASH`) is too small for its payload structure. The exact dependency is `yaml2obj | not obj2yaml | FileCheck`; risk area is safe bounds checking in part decoders.
