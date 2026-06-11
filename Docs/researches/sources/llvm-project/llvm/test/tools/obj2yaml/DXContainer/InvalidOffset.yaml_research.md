# Research: sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/InvalidOffset.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/InvalidOffset.yaml`
Purpose: negative test for yaml2obj rejecting impossible `PartOffsets` that do not leave enough room for data. Important check is the exact diagnostic `Offset mismatch, not enough space for data`; this is a build-time validation guard rather than obj2yaml parsing coverage.
