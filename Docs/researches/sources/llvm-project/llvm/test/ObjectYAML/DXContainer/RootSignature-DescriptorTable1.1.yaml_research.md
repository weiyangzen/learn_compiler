# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-DescriptorTable1.1.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-DescriptorTable1.1.yaml`
Purpose: v1.1 descriptor-table counterpart with descriptor-range flags enabled. Important fields are `Version: 2`, a single `SRV` range with `DATA_STATIC_WHILE_SET_AT_EXECUTE: true`, and the expected `RangesOffset: 44` / `StaticSamplersOffset: 68`. Study note: this validates both layout and 1.1-only range flag serialization.
