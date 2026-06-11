# Research: sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ExplicitSizeAndOffsets.yaml

Source group: `group-007191-5249b84d63e0`
Grouped report: `Docs/researches/groups/group-007191-5249b84d63e0_research.md`

## `sources/llvm-project/llvm/test/tools/obj2yaml/DXContainer/ExplicitSizeAndOffsets.yaml`
Purpose: confirms obj2yaml preserves explicitly supplied DXContainer `FileSize` and `PartOffsets` rather than recomputing different values. Important fields are the full `Header` layout and seven dummy `FKE*` parts; study note is that this is a layout-preservation test, not part-semantic decoding.
