# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-DescriptorTable1.0.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-DescriptorTable1.0.yaml`
Purpose: round-trip test for a v1.0 descriptor-table root parameter. Important fields are `ParameterType: DescriptorTable`, `NumRanges: 1`, a single `SRV` range with unbounded `NumDescriptors: -1`, explicit register/space/start offset, and computed `RangesOffset: 44` in the expected output. Study note: table/range offset calculation is part of the behavior under test.
