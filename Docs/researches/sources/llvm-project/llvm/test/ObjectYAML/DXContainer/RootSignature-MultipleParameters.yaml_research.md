# Research: sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-MultipleParameters.yaml

Source group: `group-006986-b1835a1eca8f`
Grouped report: `Docs/researches/groups/group-006986-b1835a1eca8f_research.md`

## `sources/llvm-project/llvm/test/ObjectYAML/DXContainer/RootSignature-MultipleParameters.yaml`
Purpose: exercises a multi-parameter root signature spanning constants, descriptors, and a descriptor table. Important visible items are two `Constants32Bit` parameters, one `SRV` root descriptor, one descriptor table with `DESCRIPTORS_STATIC_KEEPING_BUFFER_BOUNDS_CHECKS`, and the expected recomputed counts/offsets (`NumRootParameters: 4`, `StaticSamplersOffset: 140`, `RangesOffset: 116`). Risk/study note: although the input says `NumRootParameters: 3`, the actual parameter list has four entries; the round-trip expectation shows ObjectYAML canonicalizes to the real count.
